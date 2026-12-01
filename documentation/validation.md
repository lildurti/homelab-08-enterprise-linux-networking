# Technical validation notes

Run commands only on the owned lab systems. These are representative verification commands, not an installation script.

## Kali (local shell)
```bash
ip -br addr
ip route
nmcli device status
sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding
ping -c 4 192.168.50.20
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive admin@192.168.50.20
ssh -i ~/.ssh/rhel_lab_ed25519 admin@192.168.50.20
nmap -n -sT -sV -p 22,80,443,631,9090 192.168.50.20
```

## RHEL
```bash
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|pubkeyauthentication|permitrootlogin|kbdinteractiveauthentication'
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --query-service=ssh
sudo firewall-cmd --zone=internal --query-service=ssh
sudo ss -ltnp | grep ':22'
ping -c 4 google.com
```

Expected: public SSH service `no`, internal `yes`. Final recorded RHEL ping: 4 replies, 0% loss, 6.276 ms average RTT. This is a small connectivity sample, not a performance benchmark.

## NAT-side verification (completed)

On RHEL: `sudo tcpdump -ni enp0s3 'tcp port 22 or icmp'`. A localhost-bound VirtualBox NAT rule on the macOS host forwarded TCP 2222 to guest TCP 22. The capture showed incoming SYNs and ICMP administrative prohibition responses. The macOS SSH connection timed out during banner exchange; this corroborates the guest capture. The temporary rule was deleted with `VBoxManage controlvm "RHEL9-Server" natpf1 delete "lab-ssh-audit"`.

## Recovery and maintenance

Snapshot attributes were supplied for both named baselines; restore has not been tested. No independent backup is documented. Clipboard integration works as reported but mixed Guest Additions installations remain. Do not publish secrets or VM images.
