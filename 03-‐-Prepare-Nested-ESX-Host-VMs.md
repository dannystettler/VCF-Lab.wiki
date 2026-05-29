# Prerequisites

Network:
- Jumbo frames: enabled
- VLANs:  at least 4-5 VLANs available for Management (Host and VMs), VSAN, VMOTION and Overlay. More as needed

Host running the nested ESX VMs must have:
- running ESX 8.0 U3 or later
- a trunc portgroup configured
  - VLAN ID: all (4095)
  - Promiscuous mode: Accept
  - MAC address changes: Accept
  - Forged transmits: Accept

# Create VM Object
- Guest OS: Other - VMware ESXi 8.0 or later
- CPU: 12 (when using VCFA: 24)
  - Hardware virtualization: activate Expose hardware assisted virtualization to the guest OS
- Memory: 96 GB
- Harddisk:
  - Disk1: 32 GB (thin)
  - Disk2: 900 GB (thin) / 1500 GB (thin when VCFA will be installed)
- Network:
  - Nic1: Trunk Portgroup (4095)
  - Nic2: Trunk Portgroup (4095)
- CD/DVD Drive: Datastore ISO with desired version of ESXi Build
  - use the file from the Depot located /PROD/COMP/ESX_HOST/VMware-VMvisor-Installer-9.x.y.z.aaaaaaa.iso

## Base configuration of ESXi on console

- configure static IP address
- configure name with FQDN
- configure DNS Servers and DNS suffix
- activate SSH

## Configure NTP using Webclient

<img width="1540" height="707" alt="image" src="https://github.com/user-attachments/assets/e1b84ae8-04d1-4a22-a691-0cfa354f04c0" />


## Transfer VIB for VSAN ESA mockup
When you need to cheat the VCF System because you don't have a certified VSAN ESA Node there are a few options. In the past this was achieved by installing a small VIB on every host to satisfy the compatibility checks. The latest option is to configure the VCF installer or the SDDC Manager to skip these tests. (see https://williamlam.com/2025/09/enhancement-in-vcf-9-0-1-to-bypass-vsan-esa-hcl-host-commission-10gbe-nic-check.html)

However, I'm still a fan to just installing the VIB, so I just stick with this solution for the moment. The procedure is quite simple. Transfer the VIB to the host ans install it with a SSH session. done.
Use this file: [https://github.com/dannystettler/VCF-Lab/blob/main/nested-vsan-esa-mock-hw.vib] and trasfer it to the VM Host

```   scp nested-vsan-esa-mock-hw.vib root@<esx-host-ip>:/tmp   ```

## SSH into host to install VIB, recreate the server certificate and perform a final reboot 
Login with root into ESX and perform the following commands

```
esxcli software acceptance set --level CommunitySupported
esxcli software vib install -v /tmp/nested-vsan-esa-mock-hw.vib --no-sig-check

/sbin/generate-certificates

reboot
```

**--> Now it's a good moment to snapshot or to templatize the VM <--** 


