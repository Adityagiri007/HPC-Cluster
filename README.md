# HPC-Cluster

Setup of an HPC cluster in the `param.com` domain on Ubuntu Linux virtual machines (VMware), with an internal cluster network and a separate external (DMZ) network for user access.

![Cluster architecture](architecture.png)

## Networks

| Network | Subnet | VMware adapter | Purpose |
|---|---|---|---|
| Internal | 192.168.100.0/24 | VMnet1 (Host-only) | Communication between cluster nodes |
| External / DMZ | 192.168.110.0/24 | VMnet8 (NAT) | User access, and internet access for the head node |

## Nodes

| Node | Hostname | IP address | Role |
|---|---|---|---|
| Head | head.param.com | 192.168.100.128, 192.168.110.128 | DNS (BIND9) and NTP (Chrony) server |
| Storage | storage.param.com | 192.168.100.20 | NFSv4 shared storage |
| LDAP | ldap.param.com | 192.168.100.30 | Directory service node |
| Master 1 | master1.param.com | 192.168.100.50 | Cluster master node |
| Master 2 | master2.param.com | 192.168.100.60 | Cluster master node |
| Compute 01 | compute-01.param.com | 192.168.100.101 | Runs workloads |
| Compute 02 | compute-02.param.com | 192.168.100.102 | Runs workloads |
| Compute 03 | compute-03.param.com | 192.168.100.103 | Runs workloads |
| Login | login.param.com | 192.168.110.70 | Gateway for external users (via VPN or SSH) |

## Services

### DNS (BIND9 split-horizon)

The head node answers differently depending on who is asking:

- **Internal view:** all cluster records, reverse lookups and recursion.
- **External view:** only the `head` and `login` records (plus login aliases), with no recursion, zone transfers or reverse lookups.

### Shared storage (LVM + NFSv4)

A dedicated 25 GB disk is managed with LVM and shared over NFSv4.

| Share | Size | Access | Use |
|---|---|---|---|
| /exports/home | 5 GiB | Read-write, compute nodes | User home directories |
| /exports/project | 8 GiB | Read-write, internal network | Project and scratch data |
| /exports/opt | 2 GiB | Read-only, internal network | Shared software |

### Time synchronisation (Chrony)

The head node syncs with the India NTP pool (`in.pool.ntp.org`) and serves time to the internal nodes. If the internet connection drops, it keeps serving its local time.

## Setup guides

Follow these in order.

| Step | Guide | Covers |
|---|---|---|
| 1 | [DNS server](1.DNS%20Server%20Configuration%20%281%29.md) | Head node networking and BIND9 |
| 2 | [Storage node](2.Storage%20Node%20Configuration%20%281%29.md) | LVM and NFSv4 |
| 3 | [NTP server and clients](3.Chrony%20Server%20%26%20Client.md) | Chrony |
| 4 | [LDAP node preparation](4.LDAP%20Node.md) | DNS records, static IP and time sync |

## Not yet documented

- LDAP directory service installation
- DHCP server on the head node
- Master, compute and login node setup
