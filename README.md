# Security Home Lab — pfSense + Splunk SIEM

A self-built, segmented network security lab running on VMware Workstation. This
project documents the design and implementation of a firewall-protected internal
network with centralized log collection and analysis (SIEM), built from scratch
to practice blue-team / SOC fundamentals: network segmentation, log pipelines,
and detection engineering.

> **Status:** Phase 1 complete — perimeter firewall, SIEM, and a working
> log pipeline from firewall to SIEM are operational.

---

## 1. Why this lab exists

The goal is to replicate, at small scale, the core of what a Security Operations
Center (SOC) actually runs on: many devices on a controlled network, all shipping
their logs to a central SIEM, where an analyst searches, correlates, and builds
detections. Rather than following a single tutorial, every component here was
designed deliberately and every failure was diagnosed and documented — the
troubleshooting log at the end is the part I'm proudest of.

---

## 2. Architecture

### 2.1 Host environment

| Item | Spec |
|------|------|
| Host machine | Lenovo Legion R700 (laptop) |
| CPU | AMD Ryzen 7 5800H (8C / 16T) |
| RAM | 16 GB |
| Host OS | Windows 11 |
| Hypervisor | VMware Workstation Pro |
| Virtualization | AMD-V (SVM Mode) enabled in BIOS |

### 2.2 Network topology

The lab uses a perimeter firewall (pfSense) as the single gateway between an
isolated internal network and the outside world. All internal hosts sit behind
it; nothing reaches the internet except through pfSense.

```
                         Internet
                            |
                  VMware NAT (VMnet8)
                   192.168.216.0/24
                            |
                     +------------+
                     |  pfSense   |
                     |  Firewall  |
                     |            |
                 WAN | em0        |  em1 LAN
            216.x ---+            +--- 192.168.1.1/24
                     +------------+
                            |
                  Host-only (VMnet1)
                   192.168.1.0/24   <-- internal lab network
                            |
              +-------------+-------------+
              |                           |
       +------------+              +--------------+
       |  Splunk    |              |  Win11 Host  |
       |  SIEM      |              |  (mgmt via   |
       | 192.168.1.20|             |  192.168.1.10)|
       +------------+              +--------------+
```

### 2.3 Design decisions

| Decision | Rationale |
|----------|-----------|
| pfSense WAN on NAT, LAN on Host-only | Puts all lab hosts *behind* the firewall on an isolated internal segment. Host-only = pfSense controls and routes all internal traffic; NAT side is only the firewall's uplink. |
| Static IP for the SIEM (`192.168.1.20`) | A SIEM's address must be stable — every log source points at it. DHCP would let the address drift and break the pipeline. |
| Dedicated Splunk index (`pfsense`) | Keeps firewall data isolated for retention, access control, and clean searching — standard practice vs. dumping everything in `main`. |
| Splunk runs as a non-root user | Least-privilege: a compromised SIEM process shouldn't own root. (This had a real consequence — see troubleshooting #5.) |
| Host field set to source IP | Lets each event be traced to the device that produced it — essential once multiple sources feed in. |

---

## 3. Components

### 3.1 pfSense (perimeter firewall) — `192.168.1.1`

- pfSense CE 2.8.1 (AMD64), FreeBSD-based.
- Two interfaces: `em0` (WAN / NAT uplink), `em1` (LAN / internal).
- LAN configured with static IP `192.168.1.1/24` and a DHCP pool
  (`192.168.1.100`–`192.168.1.200`) for future internal hosts.
- Acts as gateway, DHCP server, and DNS forwarder for the internal network.
- Configured to forward all system logs to the SIEM via syslog.

### 3.2 Ubuntu Server (SIEM host) — `192.168.1.20`

- Ubuntu Server 24.04 LTS, headless.
- Static IP, OpenSSH enabled for remote administration from the Win11 host.
- Root filesystem expanded to use the full virtual disk (LVM default only
  allocates ~50%; see troubleshooting #4).

### 3.3 Splunk Enterprise (SIEM) — `http://192.168.1.20:8000`

- Splunk Enterprise 10.2.0, free license (500 MB/day indexing — ample for a lab).
- Runs as the non-root `splunk` user.
- UDP data input listening on **port 5514** (high port chosen deliberately —
  see troubleshooting #5), writing to a dedicated `pfsense` index with
  sourcetype `pfsense`.

---

## 4. The log pipeline

This is the heart of the lab — the same data flow a real SOC depends on:

```
  pfSense                                   Splunk
  (192.168.1.1)                             (192.168.1.20)
       |                                          |
       |   syslog over UDP : port 5514            |
       +----------------------------------------->|  UDP input listener
                                                  |  index=pfsense
                                                  |  sourcetype=pfsense
                                                  |       |
                                                  |  auto field extraction
                                                  |       |
                                                  v       v
                                              Search & analysis (SPL)
```

**Configuration summary**

- *Splunk side (receiver):* Settings → Data inputs → UDP → port `5514`,
  sourcetype `pfsense`, host method = IP, index `pfsense`.
- *pfSense side (sender):* Status → System Logs → Settings →
  Remote Logging Options → Enable, remote server `192.168.1.20:5514`,
  contents = Everything.

**Verification**

```spl
index=pfsense
```

Returns live events with `host=192.168.1.1`, `source=udp:5514`,
`sourcetype=pfsense`. Pipeline confirmed working end to end.

A few starter queries used to explore the data:

```spl
index=pfsense | stats count by host        # event volume per source
index=pfsense sshguard                      # SSH brute-force protection events
```

---

## 5. Troubleshooting log

The most valuable part of building this by hand. Each entry is a real problem
that came up, the diagnosis, and the fix.

**1. VirtualBox dead-end on Apple Silicon**
First attempted on an M3 MacBook; VirtualBox can't usefully run x86 guests on
ARM, and most security tooling is x86-only. *Fix:* moved the lab to the x86
Ryzen laptop and switched to VMware Workstation Pro.

**2. pfSense interface assignment — VLAN misstep**
During interface assignment, answered "yes" to the VLAN prompt and got stuck in
VLAN config. *Fix:* re-ran assignment, answered "no" — a lab this size doesn't
need VLANs. *Lesson:* read each console prompt before answering.

**3. Can't reach the pfSense web UI — subnet mismatch**
pfSense LAN was `192.168.1.x` but VMware's Host-only adapter (VMnet1) defaulted
to `192.168.222.x`, so the host couldn't reach `192.168.1.1`. *Fix:* set VMnet1
to the `192.168.1.0/24` subnet, **disabled VMware's built-in DHCP** on it (to
avoid clashing with pfSense's DHCP — one broadcast domain, one DHCP server), and
gave the host adapter a static `192.168.1.10`. *Lesson:* two hosts must share a
subnet to talk at layer 2; only one DHCP server per segment.

**4. Ubuntu LVM only used half the disk**
The guided LVM install allocated ~19 GB of a 40 GB disk to `/`, leaving the rest
as unused free space — too little for Splunk's growing index. *Fix:* edited the
logical volume during install to consume the full volume group (~37 GB).

**5. Splunk couldn't bind UDP 514 — "port 514 is not available"**
Because Splunk runs as a *non-root* user (a deliberate least-privilege choice),
it has no permission to bind ports below 1024 (privileged ports). *Fix:* used
high port **5514** on both ends. *Lesson:* this is the concrete trade-off of
running services unprivileged — it directly ties the "don't run as root"
security practice to the Linux privileged-port mechanism.

**6. DNS resolution failed (could ping IPs, not domains)**
`ping 8.8.8.8` worked but `ping google.com` failed
("Temporary failure in name resolution") — classic *network-up-but-DNS-down*
symptom. Connectivity through pfSense was fine; name resolution wasn't.
*Fix (temporary):* pointed `/etc/resolv.conf` at `8.8.8.8` to proceed.
*Follow-up:* pfSense's DNS forwarder needs proper configuration for a permanent
fix (planned).

**7. Splunk install — wrong directory / typo'd flag**
Hit `dpkg: cannot access archive` (ran the command from the wrong directory than
where the `.deb` was) and `wget: invalid option -- '0'` (typed `-0` instead of
`-O`). *Fix:* corrected the working directory and the flag; switched to SSH so
long commands could be pasted instead of hand-typed. *Lesson:* a SIEM install is
many commands long — get into the remote shell early.

---

## 6. Skills demonstrated

- **Virtualization & networking:** VMware Workstation networks (NAT vs Host-only),
  virtual NIC and subnet design, gateway/DHCP/DNS fundamentals.
- **Firewall administration:** pfSense deployment, interface assignment, LAN/DHCP
  configuration, remote syslog forwarding.
- **Linux server administration:** Ubuntu Server install, static networking,
  LVM partitioning, SSH, service ownership and least-privilege execution.
- **SIEM / detection engineering foundations:** Splunk install and configuration,
  data inputs, custom index/sourcetype design, SPL search.
- **Troubleshooting methodology:** isolating layer-3 connectivity from DNS,
  diagnosing privileged-port restrictions, resolving subnet/DHCP conflicts.

---

## 7. Roadmap

- [ ] Add a Windows Server domain controller and a Windows 10 domain-joined host.
- [ ] Deploy Sysmon (SwiftOnSecurity config) and ship Windows logs to Splunk.
- [ ] Add a Kali attacker box on an isolated segment.
- [ ] Run attack scenarios (Atomic Red Team) mapped to MITRE ATT&CK and write
      detection rules / alerts in Splunk for each.
- [ ] Properly configure pfSense's DNS forwarder (permanent fix for #6).
- [ ] Build a Splunk dashboard summarizing firewall and host activity.

---

## 8. Notes

- All IP addresses, ports, and credentials in this document are for an isolated
  lab environment with no production exposure.
- Built and documented as a hands-on learning project; the troubleshooting log
  reflects real issues encountered during the build, not a polished after-the-fact
  account.
