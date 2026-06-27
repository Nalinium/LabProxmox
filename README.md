# Basic configuration

This setup follows the walkthrough at: https://playroom-security.com/blog/2025/12/10/building-a-proxmox-cybersecurity-home-lab/#installing-proxmox-ve

### Network
192.168.100.0/24

### Proxmox server
- IP: 192.168.100.2/24

Nmap scan output:
```bash
PORT     STATE SERVICE
22/tcp   open  ssh
111/tcp  open  rpcbind
3128/tcp open  squid-http
8006/tcp open  wpl-analytics
```

Proxmox web interface: https://192.168.100.2:8006/

Error on first connection:
*You do not have a valid subscription for this server. Please visit www.proxmox.com to get a list of available options.*

The web panel is still accessible from the host machine.

![Web Panel Proxmox](/img/proxmox_web_panel.png)

### Host machine
- IP: 192.168.100.3/24

Network option: shared with other computers
- set up IP forwarding
- set up NAT
- add the gateway 20.x.x.1
- run a DHCP server

### Add Internet connectivity to the Proxmox server to get updates

We'll share the host's connection with the Proxmox server.

Initial `/etc/network/interfaces` configuration:
```conf
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.100.2/24
        gateway 192.168.100.1
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0

iface nic1 inet manual


source /etc/network/interfaces.d/*
```

We replaced the static configuration with a DHCP bridge because we modified the host network configuration.

After modifying the config file, restart networking:

*systemctl restart networking*

Then request a DHCP lease:

*dhclient -v vmbr0*

# Connect to the Internet

The shared connection succeeded and the IP address changed.

### Network configuration
- PC Host (DHCP Server & GW): 20.x.x.1/24
- Proxmox Server: 20.x.x.64/24

### First update
We also needed to change the server date to retrieve updates.
To do that, disable NTP and set the server date manually:

```bash
root@proxmox:~# timedatectl set-ntp false
root@proxmox:~# timedatectl set-time "2026-02-14 16:54:00"
root@proxmox:~# date
Sat Feb 14 04:54:03 PM CET 2026
```

We were then able to fetch updates:

```bash
root@proxmox:~# apt update
Get:1 http://security.debian.org/debian-security trixie-security InRelease [43.4 kB]
Get:2 http://deb.debian.org/debian trixie InRelease [140 kB]
Get:3 http://security.debian.org/debian-security trixie-security/main amd64 Packages [108 kB]
...
```

We initially encountered an error caused by the Proxmox Enterprise repository (subscription required):

```
https://enterprise.proxmox.com/debian/pve trixie InRelease  401 Unauthorized
```

A solution is to edit `/etc/apt/sources.list.d/pve-enterprise.sources` and comment out its lines:

```bash
#Types: deb
#URIs: https://enterprise.proxmox.com/debian/pve
#Suites: trixie
#Components: pve-enterprise
#Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

Then create a no-subscription sources file:

```bash
nano /etc/apt/sources.list.d/pve-no-subscription.sources
```

Add the following:

```bash
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

Do the same for `/etc/apt/sources.list.d/ceph.sources`, or disable it by renaming:

```
mv /etc/apt/sources.list.d/ceph.sources /etc/apt/sources.list.d/ceph.sources.disabled
```

Now update packages and it works:

```bash
root@proxmox:~# apt update
Hit:1 http://deb.debian.org/debian trixie InRelease
Hit:2 http://security.debian.org/debian-security trixie-security InRelease
Hit:3 http://download.proxmox.com/debian/pve trixie InRelease
Hit:4 http://deb.debian.org/debian trixie-updates InRelease
70 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@proxmox:~# 
```

### First upgrade
Run:

*apt upgrade -y*

Proxmox VE was upgraded to the latest version.

# Install Wazuh VM

We'll follow the YouTube channel Connected Secure to create our first VM and configure our security tool.

### Get the image
Copy the .ova download link from the Wazuh website and go to the Proxmox shell (`/var/lib/vz`).
Create a folder `/wazuh` and use `wget` to download the .ova file.

Extract the file:

*tar -xvf {filename}*

### Create the VM
Click "Create VM" and configure:

- VM ID: 100
- Name: Wazuh
- Do not use any media
- Machine: q35
- Delete disks (if needed)
- CPU: 4 cores, type `host`
- Memory: 8192 MB

The VM is created. Transfer the disk image to the VM:

```bash
qm importdisk 100 wazuh-4.14.3-disk-1.vmdk local-lvm --format raw
```

Success: *unused0: successfully imported disk 'local-lvm:vm-100-disk-0'*

After the import completes, go to the VM's Hardware, add the imported disk, and modify the boot order to boot from the new disk.

Start the VM.

![Wazuh VM First start](/img/wazuh_vm.png)

### Configuration
IP address: 20.x.x.48/24
Open ports:
```bash
PORT      STATE SERVICE
22/tcp    open  ssh
443/tcp   open  https
1514/tcp  open  fujitsu-dtcns
1515/tcp  open  ifor-protocol
55000/tcp open  unknown
```

Access the web interface at: https://20.x.x.48

![Wazuh Web interface](/img/wazuh_web_interface.png)

# Initiate our first network: installing the firewall (pfSense)

### Network diagram

Before installing pfSense, we planned the network layout and the services we want. Below are the desired features:

- LAN Admin: an Ubuntu admin PC that can access all web interfaces (Wazuh, pfSense, etc.)
- DMZ: an Nginx reverse proxy
- LAN Servers: Wazuh SIEM and an Ubuntu Server configure as a Apache web server (more servers will be added later)
- LAN Users: an Ubuntu workstation to simulate an attacker (compromised user PC)

The diagram was created with draw.io.

![Network Scheme](/img/Schema_reseau_proxmox.png)

### Installing pfSense

First, install pfSense to segment the network between LANs. Install the ISO on the Proxmox server and create a VM with 1 CPU core and 2 GB of RAM.

Before continuing, add a network interface `vmr1` for the LAN Servers network.

Attach `vmr0` (WAN) and `vmr1` (LAN) to the pfSense VM's network adapters.

By default pfSense creates a rule to block all traffic from the WAN. To configure pfSense, install an Ubuntu VM on the LAN Servers network and use it to access the web interface at 192.168.20.1.

After configuring pfSense, the network sections (white and green blocks in the diagram) are ready.

### Creating the LAN Admin

Add another network interface to create the LAN Admin network.