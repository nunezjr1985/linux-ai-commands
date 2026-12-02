# Linux + AI Command Library — Jose Nunez

Full command lines, with full paths — the way I actually run them on a data center floor.
Started 2026-12-02. Built for screening calls and AI/GPU data center work (CoreWeave prep, Flex prep).

Rule for this library: every entry shows the WHOLE command line, what it tells you, and when you use it.
Nothing here claims experience I don't have — these are health-check, log, and hardware commands.

---

## 1. First look at a sick server (run these in order)

```bash
/bin/hostnamectl
/usr/bin/uptime
/usr/bin/free -h
/usr/bin/df -h
/usr/bin/lsblk
/usr/bin/lscpu
/usr/bin/top -b -n 1 | /usr/bin/head -30
```

- `hostnamectl` — who is this box, what OS/kernel.
- `uptime` — how long since reboot, load average.
- `free -h` — memory used/free in human-readable size.
- `df -h` — disk space per filesystem. A full disk causes half the "random" failures.
- `lsblk` — block devices and mount points, tree view of the disks.
- `lscpu` — CPU model, cores, sockets.
- `top -b -n 1` — one snapshot of top processes by CPU.

## 2. Logs — where the truth lives

```bash
/usr/bin/journalctl -p err -b
/usr/bin/journalctl -b -1 -p err
/usr/bin/journalctl -u kubelet -n 100 --no-pager
/usr/bin/dmesg -T | /usr/bin/tail -50
/usr/bin/dmesg -T | /bin/grep -i -E "error|fail|aer|mce"
```

- `journalctl -p err -b` — only errors from this boot.
- `journalctl -b -1` — the PREVIOUS boot. This is the one that shows why it crashed.
- `journalctl -u <service>` — one service's log (example: kubelet).
- `dmesg -T` — kernel ring buffer with timestamps: hardware errors, PCIe, memory.

## 3. My signature move — cat piped to grep

```bash
/bin/cat /var/log/messages | /bin/grep -i error
/bin/cat /var/log/syslog | /bin/grep -i -E "nvrm|xid|gpu"
/usr/bin/journalctl -b | /bin/grep -i "xid"
```

- Pipe a log through grep to pull only the lines that matter.
- On GPU hosts, grep for `xid` — NVIDIA Xid errors are the GPU telling you what failed.

## 4. GPU health — the AI commands

```bash
/usr/bin/nvidia-smi
/usr/bin/nvidia-smi -q
/usr/bin/nvidia-smi --query-gpu=index,name,temperature.gpu,utilization.gpu,memory.used,memory.total,ecc.errors.uncorrected.volatile.total --format=csv
/usr/bin/nvidia-smi topo -m
/usr/bin/dcgmi health -c
/usr/bin/dcgmi diag -r 3
```

- `nvidia-smi` — the one-screen GPU health check: temp, power, memory, processes.
- `nvidia-smi -q` — the full report, including ECC errors and clocks.
- `--query-gpu` — pull just the fields you want, CSV format for reports.
- `topo -m` — how the GPUs are connected to each other (NVLink/PCIe topology).
- `dcgmi health -c` — DCGM health check across the GPUs.
- `dcgmi diag -r 3` — DCGM diagnostics, level 3 (longer, deeper run).

## 5. Network — is the NIC up, is the link clean

```bash
/usr/sbin/ip -br link
/usr/sbin/ip addr show
/usr/bin/ss -tulpn
/usr/sbin/ethtool eth0
/usr/sbin/ethtool -S eth0 | /bin/grep -i -E "error|drop|crc"
/usr/bin/lspci | /bin/grep -i -E "ethernet|network|infiniband"
```

- `ip -br link` — every interface, up or down, one line each.
- `ss -tulpn` — what is listening on what port, and which process.
- `ethtool <nic>` — link speed, duplex, link detected yes/no.
- `ethtool -S` — NIC counters: errors, drops, CRCs. Dirty counters = physical layer problem.
- `lspci` — confirm the card itself is seen by the machine.

## 6. InfiniBand / fabric (read-only checks — I check, I don't configure)

```bash
/usr/sbin/ibstat
/usr/bin/ibv_devinfo
/usr/sbin/iblinkinfo
```

- `ibstat` — IB port state and rate. Port should say Active with the full rate.
- `ibv_devinfo` — the IB devices the OS sees.

## 7. Hardware inventory and errors

```bash
/usr/bin/lspci
/usr/bin/dmidecode -t memory
/usr/sbin/smartctl -H /dev/sda
/usr/bin/sensors
/usr/bin/ipmitool sensor
/usr/bin/ipmitool sel list
```

- `dmidecode -t memory` — DIMMs: size, slot, speed. Spot the missing or mismatched stick.
- `smartctl -H` — drive SMART health verdict.
- `sensors` — temperatures and fan speeds (lm-sensors).
- `ipmitool sensor` — BMC sensor readings: temps, fans, voltages.
- `ipmitool sel list` — the BMC event log: hardware events with timestamps.

## 8. Services and reboot control

```bash
/bin/systemctl status sshd
/bin/systemctl --failed
/bin/systemctl restart <service>
/usr/bin/journalctl -u <service> -f
```

- `systemctl --failed` — every failed unit on the box, first place to look.
- `journalctl -u <service> -f` — follow a service's log live while you test.

## 9. Disk and file hunting

```bash
/usr/bin/du -sh /var/log/*
/usr/bin/find /var -type f -size +1G 2>/dev/null
/usr/bin/lsof +L1
```

- `du -sh /var/log/*` — which log is eating the disk.
- `find /var -size +1G` — files over 1 GB under /var.
- `lsof +L1` — deleted files still held open (space that df shows but du can't find).

## 10. The order I work a node (my method)

1. Power and link first — physical layer before software, always.
2. `nvidia-smi` — GPU alive? ECC errors? Temps?
3. `dmesg` + `journalctl -p err` — what does the kernel say?
4. `ipmitool sel list` — what does the BMC remember?
5. NIC counters (`ethtool -S`) — is the fabric clean?
6. Only then software: services, drivers (`nvidia-smi` shows the driver version), config.

---

## 11. AI switches — read-only health checks (I check links, I don't program the fabric)

### SONiC (open network OS on many AI back-end switches)

```
show interfaces status
show interfaces counters
show lldp neighbors
show platform environment
show version
show reboot-cause
```

- `show interfaces status` — every port: up/down, speed, FEC. The first check on any AI switch.
- `show interfaces counters` — per-port traffic and error counters.
- `show lldp neighbors` — what is actually plugged into each port, per the neighbor itself.
- `show platform environment` — fans, PSUs, temperatures inside the switch.
- `show reboot-cause` — why the switch last rebooted.

### NVIDIA Cumulus Linux (NVUE commands)

```
nv show interface
nv show interface swp1
nv show lldp
nv show system health
```

### Arista EOS

```
show interfaces status
show interfaces counters errors
show lldp neighbors
show environment all
show version
```

Same idea on every platform: port status, counters/errors, LLDP neighbors, environment (fans/power/temp), version. Learn one platform's words and the others translate.

## 12. AI administration — cluster level (read-only first)

### Slurm (the scheduler on most HPC/AI clusters)

```bash
/usr/bin/sinfo
/usr/bin/sinfo -N -l
/usr/bin/squeue
/usr/bin/squeue -u <user>
/usr/bin/scontrol show node <nodename>
```

- `sinfo` — partitions and node states: idle, allocated, down, drain.
- `squeue` — running and pending jobs.
- `scontrol show node` — one node's full detail, including why it is drained/down.

### Kubernetes (read-only checks only)

```bash
/usr/local/bin/kubectl get nodes
/usr/local/bin/kubectl describe node <nodename>
/usr/local/bin/kubectl get pods -A | /bin/grep -v Running
```

- `get nodes` — node Ready / NotReady at a glance.
- `describe node` — conditions, capacity, and what is pressuring the node.
- The `grep -v Running` trick — show only the pods that are NOT healthy.

### BMC / Redfish (out-of-band, when the OS is dead)

```bash
/usr/bin/curl -k -u <user>:<pass> https://<bmc-ip>/redfish/v1/Systems
/usr/bin/curl -k -u <user>:<pass> https://<bmc-ip>/redfish/v1/Chassis
/usr/bin/ipmitool -I lanplus -H <bmc-ip> -U <user> -P <pass> power status
/usr/bin/ipmitool -I lanplus -H <bmc-ip> -U <user> -P <pass> sel list
```

- Redfish is the modern BMC API — same idea as iDRAC / iLO / Supermicro IPMI web pages, over HTTPS.
- `ipmitool ... power status` and `sel list` remotely — the remote version of the local checks in section 7.

## Public sources (real, public — pulled 2026-12-02)

- NVIDIA DCGM command reference — every `dcgmi` command: https://docs.nvidia.com/datacenter/dcgm/latest/reference/command-line-reference/dcgmi/index.html
- NVIDIA DCGM feature overview with worked `dcgmi` examples: https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/feature-overview.html
- Enterprise SONiC configuration for AI fabric (rail-optimized Clos, interface/BGP checks): https://docs.asternos.com/aidc/technical-docs/enterprise-sonic-os-configure-ai-fabric-data-center/
- AI data center switch CLI comparison — SONiC vs Cumulus vs Arista EOS side by side: https://www.naddod.com/decision-guide/ai-data-center-switch-cli-comparison-naddod-vs-cumulus-vs-eos
- Slurm monitoring commands (sinfo / squeue / scontrol) explained: https://uwaterloo.ca/math-faculty-computing-facility/monitoring-slurm-system-nodes-partitions-jobs-teaching
- The Linux man pages themselves: every command above has one — run `man <command>`.

## Honest scope (what this library is NOT)

- I run health checks, read logs, and prove hardware root cause.
- I do not write firmware, I do not author automation/scripts professionally, and I have not configured InfiniBand fabrics or production GPU clusters — I check and validate them.
