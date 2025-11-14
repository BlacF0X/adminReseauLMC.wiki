adminReseauLMC Wiki

Students:

    Breitenstein Lucas

    Stocq Martin

    Mertens Corentin

## Network diagram

<img src="https://github.com/user-attachments/assets/721a0a0e-cdae-46e3-bdb3-1f3a3c7c2e54" alt="diagrameAdRes" style="max-width:900px; width:100%; height:auto; display:block; margin:auto;" />


## pfSense Installation

We access the firewall console (fnws1701) via Hyp04 and proceed with the installation of pfSense.
The static IP is set to 172.31.90.17, while both the default gateway and DNS are 172.31.90.254.
<img src="https://github.com/user-attachments/assets/ee027c50-75ac-4e35-9363-3d2ea903d2a0" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

At this stage, interfaces can be assigned and configured (WAN, LAN, OPT1).
<img src="https://github.com/user-attachments/assets/b14c4469-b97b-401a-9526-1e9d95b820f7" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

By selecting option 2, you can view available interfaces and choose the one to configure.
WAN Configuration

    IP: 172.31.90.17/24

    Default Gateway: Yes

    IPv6: No

    New IPv6 Address: Enter

    DHCP Server: No

    Revert to HTTP: No

LAN Configuration

    DHCP: No

    IP: 172.31.80.217/24

    IPv6: No

    DHCP Server: No

    Revert to HTTP: No

You can now access pfSense at the defined IP address.

On Linux, Remmina is required to connect to a remote desktop session.
https://remmina.org/
<img src="https://github.com/user-attachments/assets/483263a0-87f4-431d-8668-f0f067765524" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" /> <img src="https://github.com/user-attachments/assets/0c048007-bb3b-4afd-8e62-5e1b20b4fe70" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

We connect to the jumpserver with the following credentials:

    Username: stu17

    Password: (personal)

<img src="https://github.com/user-attachments/assets/7be229b8-28c4-4ee4-8be8-ac98dd858703" alt="image-1" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

After logging in, we can proceed with VLAN interface configuration.
VLAN Configuration

In Interfaces > Assignments > VLANs, create a VLAN with GID0 as the VLAN Tag and attach it to VMNet (OPT1).
<img src="https://github.com/user-attachments/assets/eca27ab1-c2c6-497c-9552-3bd71046d5ea" alt="image-2" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Create the VLAN on the vtnet2 interface with tag 170.
<img src="https://github.com/user-attachments/assets/829611e7-4d80-419a-a28d-9e85e656830f" alt="image-3" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Then, create an OPT2 interface based on VLAN 170.

Configuration:

    IP: 10.17.0.254/24

    IPv4 Configuration Type: Static IPv4

<img src="https://github.com/user-attachments/assets/163a507d-c0e3-43aa-bdf3-fddd7475fb28" alt="image-4" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

In Firewall > Rules > OPT2, add a rule to allow traffic.
<img src="https://github.com/user-attachments/assets/db64210f-3a5f-4b7a-a37a-66e1d2165058" alt="image-5" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Then configure the DHCP server with a pool from 10.17.0.50 to 10.17.0.100.
Be sure to change the DHCP backend to Kea DHCP under Advanced > Networking.
<img src="https://github.com/user-attachments/assets/3e35c494-aadd-4ab9-b011-d70d5bc03627" alt="image-19" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" /> <img src="https://github.com/user-attachments/assets/bcd03c74-6f8f-4252-9ef3-458bdfe5d1cc" alt="image-6" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

The firewall is now fully configured and ready to use.
Proxmox Installation on hyps1701
<img src="https://github.com/user-attachments/assets/00001e1c-d353-43a8-8344-4d8f9e7cefe6" alt="image-7" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Ensure that the target disk is set to 8.00 GB.
<img src="https://github.com/user-attachments/assets/5edbede3-8f39-4f24-ad3d-f7b85d09f115" alt="image-8" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Create your password and provide an email address.
<img src="https://github.com/user-attachments/assets/5257df3a-4523-4ae6-8c89-2bc96aa9c4d5" alt="Screenshot from 2025-10-23 16-18-21" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />
Management Network Configuration

Update the hostname (FQDN) and the IP address accordingly.
<img src="https://github.com/user-attachments/assets/2e7fbacb-6e8a-460e-98cc-12327d84e99c" alt="image-9" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Summary of configuration settings:
<img src="https://github.com/user-attachments/assets/1f11becf-e7b5-4c71-be25-c0c64f870d7c" alt="image-10" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

After installation, connect to the management address displayed in the terminal.
<img src="https://github.com/user-attachments/assets/7b61e211-63ca-4cf7-b1f1-a25c0d184f3f" alt="image-11" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Once connected to 172.31.80.17:8006 through pfSense, log in as:

    Username: root

    Realm: Linux PAM

<img src="https://github.com/user-attachments/assets/acd47cf3-4fdf-4605-88e5-caca423a26f0" alt="image-12" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />
Linux Bridge and Storage Setup

Create a Linux Bridge on the hypervisor.
<img src="https://github.com/user-attachments/assets/1a641f51-46e1-4565-9879-18f793d07935" alt="image-13" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Configure mirror storage as shown below.
<img src="https://github.com/user-attachments/assets/c88dc63f-d9c8-4e57-a186-ec9fe876f24d" alt="image-14" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Go to the local disk of the hypervisor and upload the ISO image directly.
<img src="https://github.com/user-attachments/assets/3eb4dc3c-409d-4ba2-b280-d2f01ac11326" alt="image-15" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />
VLAN and VM Creation

Create a Linux VLAN.
<img src="https://github.com/user-attachments/assets/3e8eaa45-1902-48b4-b097-babacc716aef" alt="image-17" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Test connectivity with a ping to 10.17.0.254.
<img src="https://github.com/user-attachments/assets/e033eaae-6455-45db-b004-e8045f765032" alt="image-18" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Create the virtual machine.
<img src="https://github.com/user-attachments/assets/4f757cdf-d918-4bf4-8a33-a8958eeaed4d" alt="image-20" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />
Update

We are currently stuck at the image selection step during the Debian installation on the VM.
It seems to be a connection issue, but the root cause is still under investigation.


****This document has been proofread and corrected (spelling & syntax) with the assistance of artificial intelligence****