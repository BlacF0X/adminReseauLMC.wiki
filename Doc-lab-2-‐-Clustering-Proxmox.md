# Students

- Breitenstein Lucas
- Stocq Martin
- Mertens Corentin

## Network diagram

## Lab 2 Procedure Documentation

For this lab, we will link your Proxmox servers into a cluster, configure a shared storage accessible to all via a SAN, and then use ZFS to allow Proxmox to leverage this space for hosting your virtual machines.

### Prerequisites: Deployment of the Second Hypervisor

To create a cluster, a second node was needed. For this, a new physical machine was prepared and Proxmox installed:
- Hostname: `hyps2702.lab.ephec-ti.be`
- IP: `172.31.80.117/24` (adding 100 to the last octet of the first hypervisor’s IP)
- Gateway and DNS Server remain `172.31.80.254`

![image](https://github.com/user-attachments/assets/1ae432eb-d96c-4268-ad0b-7bb9692ccd7c)
![image](https://github.com/user-attachments/assets/843c9c82-c714-47bd-9a1b-1ce67ab3854e)

---

## Network Interface Table

The following table summarizes each hypervisor’s interfaces.

| Hypervisor-1 | Linux Name | Logical Network | MAC Address       | Associated Proxmox Bridge |
| :----------- | :--------- | :-------------- | :---------------- | :------------------------ |
| hyps1701     | ens18      | stuMgm          | bc:24:11:5b:2e:59 | vmbr0                    |
| hyps1701     | ens19      | stuVmNet        | bc:24:11:24:8d:4e | vmNet                    |
| hyps1701     | ens20      | stuMig          | bc:24:11:10:fd:5b | mig                      |
| hyps1701     | ens21      | stuSan          | bc:24:11:ee:12:12 | san                      |

| Hypervisor-2 | Linux Name | Logical Network | MAC Address       | Associated Proxmox Bridge |
| :----------- | :--------- | :-------------- | :---------------- | :------------------------ |
| hyps1702     | ens18      | stuMgm          | bc:24:11:64:9c:58 | vmbr0                    |
| hyps1702     | ens19      | stuVmNet        | bc:24:11:ca:1b:f3 | vmNet                    |
| hyps1702     | ens20      | stuMig          | bc:24:11:5e:b4:dc | mig                      |
| hyps1702     | ens21      | stuSan          | bc:24:11:ec:6d:4b | san                      |

---

## Preparing Networks on Each Hypervisor

**Objective:** Implement three bridges:
- A bridge for storage (SAN)
- A bridge for VM migration
- A bridge for virtual machine traffic (VMs)

This step is crucial before linking the servers into a cluster.

### Step 1: Create the Storage Bridge (`san`)

This bridge is essential for communication with the shared storage. MTU 9000 (Jumbo Frames) is recommended.

1. Navigate to `Network > Create > Linux Bridge` and fill as follows:

**hyp-1**

| Field            | Value           | Role                                        |
| :--------------- | :-------------- | :------------------------------------------ |
| Name             | san             | Identifier for the bridge                    |
| IP Address / CIDR | 10.250.0.17/24  | Server address on this network               |
| Bridge Ports     | ens21           | Physical interface connected to the SAN network |

**hyp-2**

| Field            | Value            | Role                                        |
| :--------------- | :--------------- | :------------------------------------------ |
| Name             | san              | Identifier for the bridge                    |
| IP Address / CIDR | 10.250.0.117/24  | Server address on this network               |
| Bridge Ports     | ens21            | Physical interface connected to the SAN network |

---

### Step 2: Create the Migration Bridge (`migration`)

Used exclusively for moving VMs between hypervisors (avoids saturating other networks).

**hyp-1**

| Field            | Value           | Role                                              |
| :--------------- | :-------------- | :------------------------------------------------ |
| Name             | migration       | Identifier for the bridge                          |
| IP Address / CIDR | 10.250.1.17/24  | Server address on this network                     |
| Bridge Ports     | ens20           | Physical interface connected to the migration network |

**hyp-2**

| Field            | Value             | Role                                              |
| :--------------- | :---------------- | :------------------------------------------------ |
| Name             | migration         | Identifier for the bridge                          |
| IP Address / CIDR | 10.250.1.117/24   | Server address on this network                     |
| Bridge Ports     | ens20             | Physical interface connected to the migration network |

---

### Step 3: Create the VMs Bridge (`vmNet`)

Acts as a virtual switch. VLAN aware option enabled. No IP address needed.

**hyp-1**

| Field          | Value    | Role                                        |
| :------------- | :------- | :------------------------------------------ |
| Name          | vmnets   | Identifier for the bridge                    |
| Bridge Ports  | ens19    | Physical interface connected to stuVmNet    |
| VLAN aware    | Checked  | Enables VLAN traffic management              |

**hyp-2**

| Field          | Value    | Role                                        |
| :------------- | :------- | :------------------------------------------ |
| Name          | vmnets   | Identifier for the bridge                    |
| Bridge Ports  | ens19    | Physical interface connected to stuVmNet    |
| VLAN aware    | Checked  | Enables VLAN traffic management              |

Linux bridges configured:

![image1](https://github.com/user-attachments/assets/c1da1b6a-1e31-44dd-a2fb-0e5b8a38eaa5)
![image2](https://github.com/user-attachments/assets/3380167f-472b-4d36-be33-96ad4ba244d3)

---

### Step 4: Apply Configuration

Click **"Apply Configuration"** in Proxmox to activate all changes.

---

## Cluster Creation

Initialization on hyps1701:  
Via `Datacenter > Cluster > Create Cluster`, the `cluster-17` cluster was created using the migration bridge (10.250.1.17/24) as communication link.

![image](https://github.com/user-attachments/assets/ea92928c-6779-48d3-9b62-6de4722f6e80)
<img alt="image" src="https://github.com/user-attachments/assets/ba8c7f3d-98e3-4aff-9c29-270c1d44b7e6" />
<img alt="image" src="https://github.com/user-attachments/assets/a7684184-f7e5-4a02-8998-23a2d983fa90" />

Then configure the cluster to use the migration network during migrations:  
`Datacenter > Options > Migration Settings`

<img alt="image" src="https://github.com/user-attachments/assets/cbf0ccd3-1333-4c92-a087-360bb82a5307" />

---

## SAN Configuration

### 1. Create a new iSCSI target

- Go to `Datacenter > Storage > Add > iSCSI`
- Enter Portal: `10.250.0.204`
- Verify Nodes is set to `All (No restrictions)`

<img alt="image" src="https://github.com/user-attachments/assets/172c79fb-2dab-4d43-947a-70e620413dbf" />

### 2. Create a LVM based on iSCSI

- `Datacenter > Storage > Add > LVM`
- Select the iSCSI disk as base storage
- Volume: `17`
- Enable the `Shared` option
- Check Nodes is set to `All (No restrictions)`

<img alt="image" src="https://github.com/user-attachments/assets/1fab928b-ff55-4960-b072-a6aa726481cf" />

---

### Tests to perform

- Verify machines can ping each other
- Migrate one of two VMs to the new hypervisor: Right-click > Migrate

<img alt="Screenshot_from_2025-11-14_14-42-47" src="https://github.com/user-attachments/assets/248c5052-3640-40e2-a6c3-253c061106ea" />

<img  alt="image" src="https://github.com/user-attachments/assets/8eb213e8-b83b-4159-977f-86715cc493ec" />


<img alt="image" src="https://github.com/user-attachments/assets/b6d16ba1-b34f-43e6-a6a7-c5ad36f478f2" />


---

_This document has been proofread and corrected (spelling & syntax) with the assistance of artificial intelligence to ensure clarity and linguistic accuracy._
