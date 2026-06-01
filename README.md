 # BESS-UPF DPDK Mode 

 
> core PF `0000:65:00.0` (10 G), VFs `01.x`; access PF `0000:65:00.3` (1 G), VFs `19.x`.

---

## 1. Why DPDK BESS-UPF defaults to single-queue (and the fix)

Out of the box, RSS does not spread — all traffic lands on queue 0, leaving extra workers idle. Three independent
causes :

| Symptom (bessd log / testpmd) | Cause | Fix |
|---|---|---|
| `iavf_flow_create(): Failed to create parser engine` | OS-default DDP lacks GTP/IPv4 RSS flow profiles | load **COMMS DDP** |
| `OP_ADD_RSS_CFG ... Return failure -5 for cmd 45` | VF is **untrusted** (can't program RSS) | `ip link set <pf> vf N trust on` |
| `coreNAT min 1 max 2 attached 3 — fatal` | BESS NAT `max_allowed_workers_=2` | patch bessd (→8) |

### 1a. Out-of-tree ice driver (RSS-capable, builds on RT kernel)
```bash
# build host with internet:
wget "https://sourceforge.net/projects/e1000/files/ice%20stable/1.14.9/ice-1.14.9.tar.gz/download" -O ice-1.14.9.tar.gz
tar xzf ice-1.14.9.tar.gz && cd ice-1.14.9/src && make -j4
sudo cp /lib/modules/$(uname -r)/kernel/drivers/net/ethernet/intel/ice/ice.ko /tmp/ice-intree-backup.ko  # backup
sudo make install && sudo depmod -a
```

### 1b. COMMS DDP (adds GTP/PFCP/IPv4 RSS flow profiles)
Intel download 19660 → `ice_comms-1.3.63.0.zip`. The driver's `make install` puts the OS-default DDP at the
**precedence path** `/usr/lib/firmware/updates/intel/ice/ddp/` — replace it there, or it wins:
```bash
sudo rm -f /usr/lib/firmware/updates/intel/ice/ddp/ice-1.3.*.pkg
sudo cp ice_comms-1.3.63.0.pkg /usr/lib/firmware/updates/intel/ice/ddp/ice_comms-1.3.63.0.pkg
sudo ln -sf ice_comms-1.3.63.0.pkg /usr/lib/firmware/updates/intel/ice/ddp/ice.pkg
sudo cp ice_comms-1.3.63.0.pkg /lib/firmware/intel/ice/ddp/ice.pkg          # belt + braces
sudo update-initramfs -u -k $(uname -r)
sudo reboot          # E810 caches the DDP in device RAM — only a COLD boot reloads it (devlink/rmmod do NOT)
# verify after boot:
sudo devlink dev info pci/0000:65:00.0 | grep fw.app        # -> "ICE COMMS Package" 1.3.63.0
```

### 1c. Trusted VFs (required for the VF to issue OP_ADD_RSS_CFG)
```bash
sudo ip link set enp101s0f0 vf 1 mac 50:7c:6f:4a:b3:6d trust on spoofchk off   # core VF
sudo ip link set enp101s0f3 vf 3 mac 50:7c:6f:4a:b3:70 trust on spoofchk off   # access VF
```

### 1d. Verify 4-way RSS spread
```bash
# generate plain IPv4 with varying dst IP (the N6 rule hashes L3_DST); check per-queue counters:
for q in 0 1 2 3; do $KC exec upf-0 -n user-plane -c bessd -- bash -c \
  "cd /opt/bess/bessctl && ./bessctl show module coreQ${q}FastPI"; done
# expect ~even counts across Q0-Q3 (was 100% Q0 before the fix)
```

---

## 2. Multi-worker (multi-queue) configuration

The patched image lifts the NAT cap (`max_allowed_workers_` 2→8). Set worker count + reload:
```bash
$KC exec upf-0 -n user-plane -c bessd -- sed -i 's/"workers": [0-9]*/"workers": 4/' /etc/bess/conf/upf.json
$KC exec upf-0 -n user-plane -c bessd -- /charm/bin/pebble restart bessd ; sleep 12
$KC exec upf-0 -n user-plane -c bessd -- bash -c \
  'cd /opt/bess/bessctl && CONF_FILE=/etc/bess/conf/upf.json ./bessctl run up4'
```

### 2a. Pin the dataplane worker threads to isolated cores (taskset ONLY — never `chrt -f`)
> `chrt -f` (RT priority) on a busy-poll worker starves sshd and reboots the box. Use `taskset`.
The BESS dataplane workers appear as the busiest threads during a burst (named `grpcpp_sync_ser` in this build):
```bash
PID=$(pgrep -x bessd | head -1)
# during a running burst, find the 4 busiest threads = the dataplane workers, pin each to an isolated core:
W=$(sudo top -b -n1 -H -p $PID | awk 'NR>7 && $9>15 {print $1}' | head -4)
i=7; for t in $W; do sudo taskset -pc $i $t; i=$((i+1)); done   # -> cores 7,8,9,10
# IMPORTANT: pin ONLY the workers; do NOT pin the gRPC server-pool threads onto worker cores (they contend).
```

### 2b. Worker → core → queue mapping
```bash
$KC exec upf-0 -n user-plane -c bessd -- bash -c 'cd /opt/bess/bessctl && ./bessctl show worker'
# Worker ID  Status  CPU core  # of TCs  Deadend pkts
$KC exec upf-0 -n user-plane -c bessd -- bash -c 'cd /opt/bess/bessctl && ./bessctl show tc'   # traffic-class tree
```

---

## 3. NUMA, packet pool, and the multi-core scaling ceiling

BESS allocates **one packet pool per NUMA node** (`PacketPool::default_pools_[RTE_MAX_NUMA_NODES]`,
`for sid < NumNumaNodes()`), with a **512-element per-core mempool cache** (DPDK's `RTE_MEMPOOL_CACHE_MAX_SIZE` max).

- On a **single-socket** host (1 NUMA node) **all workers share ONE pool** → cross-core alloc/free traffic on the
  shared `ring_mp_mc`, plus contention on the single shared LLC. This is the classic DPDK multi-core memory-bound plateau.
- On a **multi-NUMA** host, BESS makes one pool per node, so pinning workers per node (and the NIC's queues per node)
  gives each node its own pool + memory channels → near-linear scaling. (Sub-NUMA Clustering / SNC in BIOS can split a
  single socket into 2 nodes for the same effect.)

```bash
numactl -H                      # node count + per-node CPUs/memory
lscpu | grep -iE 'NUMA|Socket|L3'
sudo dmidecode -t memory | grep -iE 'Locator|Size|Configured'   # check balanced DIMMs (same size on every channel)
# bessd pool size flag (default 262144; power-of-2; capped by the pod hugepage limit):
$KC get pod upf-0 -n user-plane -o jsonpath='{..resources}'      # hugepages-1Gi limit caps -m
# NOTE: a BIGGER pool measured WORSE here (cache locality) — pool size is NOT the lever on a single socket.
```

**Empirical scaling (this single-socket host):** 1 wkr 4.65 → 2 wkr 8.75 (~linear) → 4 wkr 8.27 (no gain) →
8 wkr 5.0 (iavf VF degrades at 8 queues). **Optimal = 2-4 workers; ceiling = single-socket memory bandwidth.**

---

## 4. GRUB / CPU isolation tuning (free cores for the generator)

To free cores for a high-rate software generator while keeping the worker cores isolated:
```bash
# /etc/default/grub  (keep a backup):
#   isolcpus=managed_irq,domain,7-10  nohz_full=7-10  rcu_nocbs=7-10  kthread_cpus=0-6,11-47
sudo cp /etc/default/grub /etc/default/grub.bak
sudo update-grub && sudo reboot
```

---

## 5. Synthetic-traffic pipeline (no PFCP) via pybess

Install a wildcard PDR + forward FAR, bypass coreNAT (0 NAT entries) and skip the 0-rule QER, keep checksum + PDR + FAR:
```python
import sys; sys.path.insert(0, "/opt/bess"); from pybess.bess import BESS
b = BESS(); b.connect(grpc_url="localhost:10514")
fdvs = lambda vs: [{"value_int": int(v)} for v in vs]
b.pause_all()
b.run_module_command("appQERLookup","set_default_gate","QosCommandSetDefaultGateArg",{"gate":6})
b.run_module_command("sessionQERLookup","set_default_gate","QosCommandSetDefaultGateArg",{"gate":4})
b.run_module_command("farLookup","add","ExactMatchCommandAddArg",
    {"gate":0,"fields":fdvs([1,1]),"values":fdvs([1,0,0,0,0,0])})
b.run_module_command("pdrLookup","add","WildcardMatchCommandAddArg",
    {"gate":0,"priority":1,"values":fdvs([0]*8),"masks":fdvs([0]*8),"valuesv":fdvs([1,1,1,1,1])})
b.run_module_command("coreFastBPF","add","BPFArg",{"filters":[{"priority":100,"filter":"ip","gate":1}]})
b.resume_all(); b.pause_all()
b.disconnect_modules("coreRxL4Cksum",ogate=0); b.connect_modules("coreRxL4Cksum","coreMetadata",ogate=0,igate=0)  # bypass NAT, KEEP cksum
b.disconnect_modules("pdrLookup",ogate=0);     b.connect_modules("pdrLookup","farLookup",ogate=0,igate=0)         # skip 0-rule QER
b.disconnect_modules("executeFAR",ogate=1);    b.connect_modules("executeFAR","coreQSplit",ogate=1,igate=0)       # forward -> 10G core TX
b.resume_all()
```
> The QER (`Qos`) here has **0 rules** → its 3-field key-extract + hash lookup always misses and applies no QoS,
> costing ~40% throughput (5.9→8.3 Mpps) for nothing. A 0-rules fast-path in `Qos::ProcessBatch`
> (`if (table_.Count()==0) emit default_gate;`) keeps the module in-pipeline at full speed.

---

## 6. Generator: kernel pktgen multiqueue (DPDK testpmd/TRex TX is broken on ice-1.14.9+COMMS-DDP)

```bash
sudo modprobe pktgen
# bind generator VFs to the kernel iavf driver (hairpin -> the UPF core VF), trust on:
for pci in 0000:65:01.0 0000:65:01.2 0000:65:01.3; do sudo dpdk-devbind.py --bind=iavf $pci; done
for n in 0 2 3; do sudo ip link set enp101s0f0 vf $n trust on spoofchk off; done
# one pktgen thread per CPU, one TX queue per stream, randomise the RSS-hashed dst IP:
G=enp101s0f0v0; C=11
sudo bash -c "echo add_device ${G}@0 > /proc/net/pktgen/kpktgend_$C"
for kv in "count 0" "pkt_size 64" "clone_skb 100" "dst_mac 50:7c:6f:4a:b3:6d" \
          "flag IPDST_RND" "dst_min 9.0.0.1" "dst_max 9.255.255.254" "queue_map_min 0" "queue_map_max 0"; do
  sudo bash -c "echo $kv > /proc/net/pktgen/${G}@0"; done
sudo bash -c "echo start > /proc/net/pktgen/pgctrl" &   # 'stop' to end
```
- `clone_skb 100` (not 100000) → smoother dst variation, fewer per-queue burst-drops.
- For a same-card 10 G physical loopback path, set the peer PF MAC to a **distinct** value (avoid the dst-MAC collision
  that makes a VF/PF loop traffic back internally): `sudo ip link set enp101s0f1 address 02:00:00:00:00:f1`.

---

## 7. Measurement helpers (pipeline-forwarded vs actual NIC-TX)

Report **both** the pipeline-forwarded rate (step before NIC TX) and the **actual NIC wire TX**:
```bash
KC="sudo /snap/bin/k8s kubectl"
# RX absorbed (port Inc/RX) and actual NIC wire TX (port Out/TX):
prx(){ $KC exec upf-0 -n user-plane -c bessd -- bash -c "cd /opt/bess/bessctl && ./bessctl show port coreFast" \
  | awk -v d=$1 '$0~d{f=1} f&&/packets:/{gsub(/,/,"");for(i=1;i<=NF;i++)if($i=="packets:"){print $(i+1);exit}}'; }
# pipeline-forwarded (egress split, sum of output gates) — reliable BESS counter:
fwd(){ $KC exec upf-0 -n user-plane -c bessd -- bash -c "cd /opt/bess/bessctl && ./bessctl show module coreQSplit" \
  | awk '/Output gates/{f=1} f&&/packets/{gsub(/,/,"");for(i=1;i<=NF;i++)if($i=="packets"){s+=$(i+1)}} END{print s}'; }
# Gbps(L1) = Mpps * (frame + 20) * 8 / 1000
```
> Caveat: the iavf NIC `Out/TX` counter under-counts; the pipeline-forwarded (coreQSplit) counter is authoritative for
> the forwarding rate, while `Out/TX` confirms packets actually reach the wire. Both are reported.

---
