# Labo 3: Active Directory Deployment and Configuration
### **Students:**
- **Breitenstein Lucas**
- **Stocq Martin**
- **Mertens Corentin**

---

## Introduction
In this laboratory, we explore the deployment and configuration of Active Directory (AD) services under Windows Server 2025. We implement a secure and structured client-server architecture.

## Prerequisites and Storage
Before starting the installation, we prepared the virtualization environment on our Proxmox hypervisors.

### Storage Modification
To manage the large ISO images required for Windows Server:
1.  **Cleanup:** We cleared and deleted the previously created ZFS storage spaces on local disks to free up space.
2.  **Wipe:** We performed a wipe of the corresponding physical disks.
3.  **Directory Creation:** We created a new "Directory" type storage space directly on the hypervisor, then referenced it at the Datacenter level to store the ISOs.

<img alt="image" src="https://github.com/user-attachments/assets/30675766-fadb-4e46-b068-abc18fb9e7a1" />

<img alt="image1" src="https://github.com/user-attachments/assets/33abb364-ecd1-4a41-9be4-70f4e33f772d" />

<img alt="image3" src="https://github.com/user-attachments/assets/6140ad37-61ab-4e02-80ad-6aedf0b95d72" />

## VLANs
We created VLANs to isolate the server and the client station:

*   **VLAN 171:** Server (10.17.1.0/24)
*   **VLAN 172:** Client (10.17.2.0/24)

**Server:**

<img alt="image4" src="https://github.com/user-attachments/assets/b1f71a45-a533-48ca-92df-586317dc67a1" />
<img alt="image5" src="https://github.com/user-attachments/assets/b8ea2eda-2e08-43c3-98d5-fa6b83cf376d" />

**Client:**

<img alt="image5" src="https://github.com/user-attachments/assets/bf287a9a-d845-4f7c-b46a-9016b6c473c0" />

Next, we configured our VLANs on pfSense (enabled DHCP, configured firewall rule pass any any):

<img alt="image7" src="https://github.com/user-attachments/assets/2da21545-dd56-493d-a0e6-2281c3bfb576" />

<img alt="image8" src="https://github.com/user-attachments/assets/bf55e97a-5e02-46e1-81dc-34387742ee92" />

<img alt="image9" src="https://github.com/user-attachments/assets/24031ff3-f84d-4259-b12f-ba4560937e05" />

## ISO Download
We downloaded the two ISO images into the Proxmox storage:

*   **Windows Server 2025 Installation ISO**
*   **VirtIO Drivers ISO**

<img alt="image9" src="https://github.com/user-attachments/assets/11f49e66-0afe-48fb-8719-b3f46a007edd" />

## Virtual Machine (VM) Installation
We deployed two distinct virtual machines located in different subnets to simulate real routing.

**Common Configuration:**
*   **Hard Drive:** 50 GB maximum (to save storage).
*   **Drivers:** Use of *virtio* drivers for better performance (`virtio-win` ISO mounted during installation).

<img alt="Screenshot_from_2025-11-24_17-15-37" src="https://github.com/user-attachments/assets/eb6ab304-48bd-48be-8180-942f6615847f" />

<img alt="Screenshot_from_2025-11-24_17-15-35" src="https://github.com/user-attachments/assets/b9336577-5094-4586-94e8-8d2bcf542ff5" />

<img alt="Screenshot_from_2025-11-24_17-15-42" src="https://github.com/user-attachments/assets/f497853b-4a0a-406c-8ebe-68302363765e" />

Drivers for the NetKVM network and Balloon memory management were installed.

<img alt="Capture d’écran du 2025-11-24 17-23-39" src="https://github.com/user-attachments/assets/c7b3a8ec-a752-4a21-b547-39535f7bc810" />

<img alt="9" src="https://github.com/user-attachments/assets/f9357986-36f6-40c7-aae1-74b4083dd8c7" />

### Server Preparation
On the server machine, we performed the following initial configurations:

*   Assigned a consistent server name.
*   Configured the time zone.
*   Set up a **static IP address** corresponding to our addressing plan.

<img  alt="90" src="https://github.com/user-attachments/assets/db9e87c7-ce01-46e8-b697-e9e98c379020" />

<img  alt="99" src="https://github.com/user-attachments/assets/74ea8000-e36b-4d03-9cb8-3f8311a565da" />

### Role Installation
We installed the necessary roles via Server Manager:
*   AD DS (Active Directory Domain Services)
*   DNS
*   DHCP
*   File Sharing

<img alt="80" src="https://github.com/user-attachments/assets/584f00bb-690f-4300-82ee-3737daa90590" />

### Domain Controller Promotion
Once the roles were installed:
1.  We promoted the server to a **Domain Controller**.
2.  We created a new forest with a root domain ending in `.lab` (e.g., `mondomaine.lab`).
3.  After restarting, we validated the domain health with the commands:
    ```
    dcdiag
    dcdiag /test:DNS
    ```

<img  alt="00" src="https://github.com/user-attachments/assets/ef59b315-75ab-4668-92f7-c02988c023e1" />

<img alt="image" src="https://github.com/user-attachments/assets/49b40fd7-5d7a-4f74-9b54-ffac876e4757" />

## Object Management (ADUC)
We use the *Active Directory Users and Computers* console to structure our directory.

### Organizational Unit (OU) Structure
To avoid using default containers, we created a clean hierarchy:
*   **Users** (For personal accounts)
*   **Groups** (For security/distribution groups)
*   **Computers** (For domain-joined machines)

<img  alt="image" src="https://github.com/user-attachments/assets/c661cdd9-3c26-4f92-85ad-73e58c777221" />
<img  alt="image" src="https://github.com/user-attachments/assets/3bb380d5-ff71-4e82-aa69-5d68264a6b32" />

## Domain Join (Client Workstation)
On the client machine:
1.  We configured the network card's DNS to point to our Domain Controller's IP.
2.  We joined the machine to the `.lab` domain.
3.  Once restarted, we moved the client machine's computer object to the *Computers* OU on the server.
4.  We tested the connection with the previously created user.

<img alt="image" src="https://github.com/user-attachments/assets/182fbc63-8b7e-4911-817e-593a302fb275" />

<img  alt="image" src="https://github.com/user-attachments/assets/a9f7def4-b001-4af8-a784-5813a37a74e0" />

## Group Policy Objects (GPO)
We centralized configuration management via GPOs. We created and linked policies for:

*   **NTP:** Synchronizing time across the fleet.
*   **Passwords:** Defining a strict complexity policy.
*   **RDP:** Enabling members of this group to connect remotely.

<img alt="image" src="https://github.com/user-attachments/assets/6c82eabc-10d0-4718-a3ff-7237e93574c5" />
<img alt="image" src="https://github.com/user-attachments/assets/633cd564-5033-430f-b8a6-aa5d63585332" />
<img alt="image" src="https://github.com/user-attachments/assets/18a3f68e-5407-4207-9b56-e15cb0ec57b7" />
<img  alt="image" src="https://github.com/user-attachments/assets/aadda36c-72d6-482d-a2f5-3753a373c333" />
<img  alt="image" src="https://github.com/user-attachments/assets/e346e21c-2e61-4005-a745-c8e76653a447" />
<img alt="image" src="https://github.com/user-attachments/assets/2c364c86-b779-4836-b88f-f1a471ff5ae4" />
