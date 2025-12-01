# Lab 4 Doc ‐ Active Directory: FSMO Roles

### Students:
- **Breitenstein Lucas**
- **Stocq Martin**
- **Mertens Corentin**

# Active Components Description

**(DC1):**
- **Role:** Primary domain controller, DNS, DHCP.
- **Initial holder of the 5 FSMO roles.**

**(DC2):**
- **New:** Additional server promoted as a domain controller.
- **Role:** Secondary DNS.
- **IP:** 10.17.1.3 (Primary DNS pointing to 10.27.1.1).

## Introduction

In this fourth lab, we deepen our knowledge of Active Directory services, focusing specifically on **FSMO (Flexible Single Master Operation)** roles. The goal is to understand the precise function of each role, observe the consequences of their unavailability, and learn how to transfer them between domain controllers.

## Prerequisites and Reading

Before starting the hands-on work, we analyzed the following resources to understand the theoretical context:
- *What is a Domain Controller* (Malwarebytes)
- *The 5 FSMO Roles in Active Directory* (Varonis)
- *Active Directory FSMO Roles in Windows* (Microsoft)

## Infrastructure Extension

To simulate role transfer and failover, we had to extend our existing infrastructure by deploying a second Domain Controller.

### Configuring the Second Domain Controller
We reused our client machine or deployed a new VM to act as a secondary DC.

1. **OS Installation:** Windows Server 2025.
2. **Network:** Configured in the server VLAN (10.17.1.2).
3. **Domain Join:** Joined the existing `.lab` domain.
4. **Promotion:** Installation of AD DS roles and promotion of the server as a Domain Controller within the existing forest.

<img alt="image" src="https://github.com/user-attachments/assets/067b0d9a-06bd-4df3-8e52-4f7e63ae5b7f" />
<img alt="image" src="https://github.com/user-attachments/assets/3331b2ad-9e57-4543-8af8-6d54e195fde8" />

## FSMO Roles Testing

We performed a series of tests by deliberately shutting down the Domain Controller holding specific FSMO roles to observe the impact.

### 1. Schema Master
**Scenario:** The DC holding the *Schema Master* role is offline.

* **Action:** Attempt to add a new attribute to the Active Directory schema via **ADSI Edit**.
* **Observation:**
  
<img alt="image" src="https://github.com/user-attachments/assets/d165314f-a46c-438a-992d-7f36e205bd65" />

  
  The operation failed. The Schema Master is the only DC authorized to process updates to the directory structure (schema). Without it, no structural changes can be made.

### 2. Domain Naming Master
**Scenario:** The DC holding the *Domain Naming Master* role is offline.

* **Action:** Attempt to add a new domain to the forest via **Active Directory Domains and Trusts**.
* **Observation:**
  
<img alt="image" src="https://github.com/user-attachments/assets/89719418-f01e-4465-b1d5-2fe2a6bd3d3f" />

  
  Creation failed. This role ensures the uniqueness of domain names in the forest. Without it, the forest cannot verify if the new domain name is valid and unique.

### 3. RID Master
**Scenario:** The DC holding the *RID Master* role is offline.

* **Action:** Attempt to create 10 new users via **Active Directory Users and Computers**.
* **Observation:**

<img alt="image" src="https://github.com/user-attachments/assets/5e625cb4-b07e-4253-8f79-70b6b9807129" />

  *Note:* Creation initially works if the local DC still possesses a pool of RIDs.

### 4. PDC Emulator

**Scenario:** The DC holding the *PDC Emulator* role is offline.

* **Action:** Changing a user's password and verifying propagation.
* **Observation:**

<img alt="image" src="https://github.com/user-attachments/assets/cf953281-d71f-41e5-b089-6b3b26b37671" />

  The PDC Emulator processes password changes immediately and handles account lockouts. Without it, password updates may take longer to replicate, and authentication failures may occur due to time synchronization issues (the PDC is also the time source).

### 5. Infrastructure Master
**Scenario:** The DC holding the *Infrastructure Master* role is offline.

* **Action:** Moving a user between two different domains and checking references via **ADSI Edit**.
* **Observation:**

Before this, we will switch the FSMO roles to the second Domain Controller :+1: 

<img alt="image" src="https://github.com/user-attachments/assets/4ea58c31-48ff-4804-86c0-aad36e3a1455" />

And now moving a user between two different domains and checking references via **ADSI Edit**.
  
<img alt="image" src="https://github.com/user-attachments/assets/794e3388-8937-41a6-aba6-2d33f7d41862" />
<img alt="image" src="https://github.com/user-attachments/assets/2e6bb65d-e793-4a8f-9acf-ea26ee1f9267" />

  This role is responsible for updating references to objects located in other domains (phantom objects). Without it, group memberships involving users from other domains may not display correctly.

## Failover Procedure

We documented the steps necessary to switch FSMO roles to the second Domain Controller in case of maintenance or failure.

### Method 1: Graphical Interface (AD Users and Computers / Domains and Trusts)

1. Right-click on the domain/icon -> **Operations Masters**.
2. Select the tab for the relevant role.
3. Click **Change**. And modify the RID, PDC, Infrastructure.

<img alt="image" src="https://github.com/user-attachments/assets/8e20c326-4c71-4e95-a34e-9f253d1c96ba" />
<img alt="image" src="https://github.com/user-attachments/assets/66c41c50-a9d1-4171-89b2-deb57672b303" />
<img alt="image" src="https://github.com/user-attachments/assets/9dd40daa-862c-4ed2-9566-e7f787da6cdd" />

For the Domain Naming Master role:

<img alt="image" src="https://github.com/user-attachments/assets/0046f8a2-c25d-42a4-b0fd-8dd24b4e3424" />

### Method 2: PowerShell (Recommended)
We can use the command `Move-ADDirectoryServerOperationMasterRole`.

Move all roles to the specified server (Example: DC01)

´´Move-ADDirectoryServerOperationMasterRole -Identity "stu17" -OperationMasterRole 0,1,2,3,4´´´


Roles before:

<img alt="image" src="https://github.com/user-attachments/assets/7bea9c3d-4261-4b08-986c-bad02f1bd9e9" />

Roles after the command:

<img alt="image" src="https://github.com/user-attachments/assets/05b05dc8-0d4e-46dd-99ae-e04f6017a4d0" />

*Note: The numbers 0-4 correspond to PDCEmulator, RIDMaster, InfrastructureMaster, SchemaMaster, and DomainNamingMaster respectively.*

## Analysis and Conclusions

### 1. Impact of FSMO Failures
* **Schema Master / Domain Naming Master:** Low immediate impact. Critical only when modifying the forest structure.
* **RID Master:** Medium impact. Blocks the creation of new objects once the local pool is exhausted.
* **Infrastructure Master:** Medium impact. Affects cross-domain references and group memberships.
* **PDC Emulator:** High/Critical impact. Affects authentication, password changes, GPO updates, and time synchronization.

### 2. Mitigation Strategies
To minimize impacts in a production organization:
* **Redundancy:** Always maintain at least two Domain Controllers.
* **FSMO Placement:** Although modern hardware allows stacking roles, ensuring the PDC Emulator is on a robust server is essential.
* **Seizing Roles:** In case of permanent failure (catastrophic hardware crash), use the "Seize" option in PowerShell (`-Force`) to force the assumption of roles on the surviving DC.
  * *Warning:* The old DC must **never** be brought back online if its roles have been seized.
