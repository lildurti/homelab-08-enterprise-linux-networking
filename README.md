# Home Lab 08 | Enterprise Linux Networking & Security Hardening

**Personal technical project · November–December 2026**  
**Platform:** Oracle VirtualBox on macOS | RHEL 9.9 | Kali Linux

## Overview

Designed, deployed and secured a two-VM Linux network with a dedicated administration subnet and a separate NAT interface for the RHEL server. Validated security controls using actual connection tests, service inspection, port scanning and packet capture rather than relying solely on configuration. This is a personal lab, not a production deployment or comprehensive security assessment.

## Results at a glance

| Control | Observed result |
|---|---|
| Internal SSH | ED25519 key-based login successful |
| Password-only SSH | Rejected without a password prompt |
| NAT-side SSH | Incoming SYN packets actively rejected with ICMP administrative prohibition |
| Internal TCP scan | 1 open, 3 filtered, 1 closed (5 tested ports) |
| RHEL internet and DNS | 4/4 ICMP replies, 0% loss in final test |
| Recovery | Two named VirtualBox snapshots documented; restore not tested |

## Architecture

![Logical network topology](topology/network-topology.svg)

| System | Interface | IPv4 address | Role |
|---|---|---|---|
| Kali | eth0 | 192.168.56.20/24 | Separate lab network |
| Kali | eth1 | 192.168.50.10/24 | Administration |
| RHEL | enp0s3 | 10.0.2.15/24 | NAT; public firewall zone |
| RHEL | enp0s8 | 192.168.50.20/24 | Administration; internal firewall zone |
| VirtualBox NAT | Gateway | 10.0.2.2 | RHEL default gateway |

The administration network uses a /24 (255.255.255.0) mask. IPv4 and IPv6 forwarding were observed disabled on both guests. The public zone name refers to a firewalld policy, not a public internet IP address.

## 1. Linux deployment and networking

Installed RHEL, created the administrative account, registered the server for updates and configured the hostname `rhel9-server.lab`. Configured persistent administration addresses via NetworkManager; verified interfaces, routes, bidirectional ping and outbound DNS resolution.

![Installation summary](screenshots/01-rhel-installation.png)

![Bidirectional ping and routing](screenshots/02-bidirectional-connectivity.png)

## 2. Remote administration and SSH hardening

Established remote access from Kali and generated a passphrase-protected ED25519 key pair. Installed only the public key on the server. Configured SSH to disable password authentication, keyboard-interactive authentication and direct root SSH login. Validated syntax with `sshd -t`, reloaded the daemon and tested both permitted key login and denied password-only login.

![Remote system administration](screenshots/04-remote-administration.png)

![SSH hardening configuration](screenshots/05-ssh-hardening.png)

![Password authentication rejected](screenshots/06-password-rejected.png)

## 3. Firewall segmentation

Assigned `enp0s8` to the internal zone using a persistent NetworkManager profile. Removed the SSH service from the public zone at runtime and in permanent configuration; retained it in the internal zone. Confirmed successful internal SSH and outbound internet connectivity. The SSH daemon was listening on all addresses, making firewall verification essential.

![Zone configuration](screenshots/07-firewall-zones.png)

![Authentication and forwarding audit](screenshots/10-authentication-audit.png)

![Firewall and internet connectivity audit](screenshots/11-firewall-and-dns-audit.png)

## 4. Network port analysis

Ran `nmap -sT -sV -p 22,80,443,631,9090 192.168.50.20` from Kali against the owned lab server.

| TCP port | Observed state | Interpretation |
|---|---|---|
| 22 | Open | OpenSSH 9.9 identified |
| 80 | Filtered | HTTP accessibility could not be established |
| 443 | Filtered | HTTPS accessibility could not be established |
| 631 | Filtered | IPP accessibility could not be established |
| 9090 | Closed | No accepting service observed; associated with Cockpit on RHEL |

The reverse DNS warning did not invalidate the IP-based scan. Only these five TCP ports were tested.

![Nmap scan evidence](screenshots/12-nmap-scan.png)

## 5. NAT-side packet-level firewall validation

Created a temporary VirtualBox forwarding rule bound to macOS loopback (`127.0.0.1:2222` → `10.0.2.15:22`). Captured traffic on the RHEL NAT interface with tcpdump, then attempted an SSH connection from macOS.

Observed TCP SYN packets from `10.0.2.2` and ICMP administrative prohibition responses from `10.0.2.15`. The capture showed 14 packets captured and zero capture drops. The host connected to the local NAT listener but timed out during the SSH banner exchange; the guest-side handshake did not complete. Removed the temporary forwarding rule afterward.

![TCP SYN and ICMP administrative rejection](screenshots/13-tcpdump-syn-reject.png)

![Packet capture summary](screenshots/14-tcpdump-summary.png)

![macOS timeout and forwarding rule removal](screenshots/15-host-timeout-and-cleanup.png)

## 6. Troubleshooting

- **Network unreachable:** A manually assigned Kali address disappeared, removing its connected route. Diagnosed with `ip route`, `ip -br addr` and `nmcli`; created a persistent connection profile.
- **SSH authentication:** Distinguished local and remote account contexts, private key location, authorized keys and server-side authentication policy.
- **Shared clipboard:** Investigated missing VirtualBox character devices, kernel module indexing, service failures and overlapping Guest Additions installations. Restored device access and disabled failing Oracle startup services; existing desktop autostart was identified and clipboard operation was reported working after reboot.

![Missing connected route](screenshots/03-routing-failure.png)

![Clipboard service and device verification](screenshots/08-clipboard-repair.png)

![Clipboard reboot test](screenshots/09-clipboard-reboot-test.png)

## 7. Recovery snapshots

Created named recovery checkpoints for both guests. Snapshot attribute screenshots document their names and descriptions; recovery by restoring the snapshots has not been tested. Snapshots are not independent backups and are not included in this repository.

![Kali snapshot attributes](screenshots/16-kali-recovery-snapshot.png)

![RHEL snapshot attributes](screenshots/17-rhel-recovery-snapshot.png)

## Skills demonstrated

TCP/IP, IPv4 subnetting, NAT, network segmentation, NetworkManager, nmcli, Linux administration, OpenSSH, ED25519, firewalld, Nmap, tcpdump, TCP/ICMP analysis, systemd, journalctl, udev and structured troubleshooting.

## Limitations and next steps

- Resolve overlapping Guest Additions installations; the clipboard workaround is operational, not a clean package repair.
- Investigate the SSH post-quantum key exchange warning.
- Expand testing beyond the selected IPv4 TCP ports; IPv6 inbound filtering and other authentication mechanisms were not independently tested.
- Verify snapshot restoration and maintain separate backups.
- Next projects: DHCP and internal DNS administration.

See [technical validation notes](documentation/validation.md) and [evidence index](documentation/evidence-index.md).

**Privacy:** Selected screenshots are original lab evidence with cropping or masking where appropriate. No private keys, VM disks, snapshots, passwords or subscription identifiers are included. Review before public upload.
