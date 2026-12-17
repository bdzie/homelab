**Phase:** 0 - Foundations
**Time spent:** ~1.5 hrs
**Status:** In progress
## Goal
Build my first Linux server VM using Hyper-V.
## What I did
- turned on Hyper-V and built `ubuntu-srv-01` (Gen 2, 4 GB RAM, 2 CPUs, 25 GB disk on E:)
- installed Ubuntu Server 26.04 LTS with LVM and OpenSSH
- fixed an audio crackle caused by Hyper-V
- patched the server with `apt`
- connected over SSH from Windows and checked the fingerprint matched
- saved a checkpoint
## Commands

```bash

# On the VM: install all updates
sudo apt update && sudo apt upgrade -y

# On Windows PowerShell: connect to the server over SSH
ssh bdzie@ubuntu-srv-01.mshome.net

# On Windows PowerShell: test the server's name resolves
ping ubuntu-srv-01.mshome.net

# On the VM: show the server's name
hostname

# On the VM: shut down cleanly
sudo shutdown now
```

## Problems & fixes
## New terms (in my own words)
- **Virtual Machine (VM):** A virtual pretend computer running inside of a real one.
- **Hypervisor:** The software that runs VMs and shares out your real CPU and RAM and disk between them. I'm using Hyper-V.
- **ISO:** A single file containing a whole install disc.
- **LTS:** Long Term Support, a version that gets security updates for 5 years.
- **UEFI:** The modern start-up program built into the motherboard, which loads the operating system, It replaced the old BIOS.
- **Secure Boot:** A UEFI feature that only starts operating systems with a trusted signature.
- **NAT:** Lets the VM reach the internet through your PC's connection (The default switch that was selected).
- **DHCP:** A device gets its network address handed to it automatically.
- **LVM:** A flexible way to manage disk space, so storage can be resized later.
- **SSH:** A secure way to control a computer remotely from terminal.
- **CIDR**: How big the network its on is, for example the bigger the number the smaller the network, basically indicated by showing where the Ip address splits from network numbers to the individual device ones.
- **LUKS:** Linus's build in disk encryption, scrambles everything on disk so if a drive is stolen it is useless without the passphrase.
## Questions for later
- What's the practical difference between Generation 1 and Generation 2 VMs?
- How does subnetting work? What does `/20` vs `/24` really mean?
- Static IP vs DHCP reservation: when would I use each?
- What is Ubuntu Pro / ESM, and should I enable it on long-term servers?
- When is disk encryption (LUKS) worth using on a server?
- How does SSH host key verification protect against man-in-the-middle attacks?
## Next time
1. Git and GitHub homelab repo
2. Grow / using LVM
3. OverTheWire Bandit
