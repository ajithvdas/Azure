# Azure Disaster Recovery: Implementing VM Backups via Recovery Services Vault

## 📌 Project Overview
This project demonstrates the end-to-end configuration of a robust backup and recovery solution within Microsoft Azure. It covers the deployment of a Recovery Services Vault, the architecture of automated backup policies, and the execution of on-demand snapshots for a Windows Server environment.

## 🛠️ Technical Stack
* **Cloud Provider:** Microsoft Azure
* **Services:** Recovery Services Vault, Azure Virtual Machines, Azure Backup
* **Operating Systems:** Windows Server 2019/2022
* **Storage:** Standard HDD/SSD (Locally-redundant storage)

## 🚀 Implementation Steps
### Phase 1: Recovery Services Vault & Policy Configuration
1. **Resource Provisioning:** Established a new Resource Group named `Backup-VM` and initialized a Recovery Services Vault titled `VM-Backup`.
2. **Vault Selection:** Navigated to the newly created vault to begin the protection workflow.
3. **Defining the Standard Policy:**
   **Subtype:** Standard 
   **Schedule:** Daily backups at 2:00 AM UTC 
   **Retention:** 90-day (3-month) retention period for daily recovery points 
4. **Extended Retention:** Configured a secondary policy, `VM-Backup-Policy-02`, to manage long-term compliance: Monthly (12 months) and Yearly (3 years) snapshots 

<img width="940" height="248" alt="image" src="https://github.com/user-attachments/assets/96b038d7-7ff4-4171-9cab-032154d095ec" />

<img width="940" height="226" alt="image" src="https://github.com/user-attachments/assets/b7ebcbb0-61c1-4024-895a-3018aa1d9820" />

<img width="756" height="554" alt="image" src="https://github.com/user-attachments/assets/accab5a2-0364-4246-b80f-1d6bbd8b33c2" />

<img width="940" height="516" alt="image" src="https://github.com/user-attachments/assets/0f019292-1d31-4c61-9e23-1ef67a3e47e4" />

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/81796d6b-e64b-48f3-b791-7731d4f8617a" />

<img width="940" height="503" alt="image" src="https://github.com/user-attachments/assets/a5f01cd7-a123-4010-b06f-142fce64be41" />

<img width="940" height="477" alt="image" src="https://github.com/user-attachments/assets/9cbc2860-3237-4cb1-b668-d5595d66f83c" />

<img width="639" height="216" alt="image" src="https://github.com/user-attachments/assets/8c7223e7-82bb-4061-89eb-69b347e34249" />

<img width="940" height="550" alt="image" src="https://github.com/user-attachments/assets/c5ae121f-5fd0-4cd4-b922-c8d27f0bbec6" />



### Phase 2: Virtual Machine Deployment
1. **Instance Configuration:** Deployed a VM named `SRV-01` within the `Backup-Resources` group 
2. **Image Selection:** Utilized `Windows Server 2019 Datacenter (Small Disk)` to optimize resource consumption 
3. **Storage & Sizing:** Selected the `Standard_B2ats_v2` size and configured the OS disk as `Standard HDD` to minimize lab costs.
4. **Regional Alignment:** Verified that the Recovery Services Vault and the VM reside in the same geographical region to ensure service compatibility

<img width="940" height="239" alt="image" src="https://github.com/user-attachments/assets/37b04501-e6db-4c2f-b940-d9c96e66f8bf" />
<img width="888" height="506" alt="image" src="https://github.com/user-attachments/assets/e55d9599-e8b4-4223-bb9d-932b9f924cdc" />
<img width="821" height="661" alt="image" src="https://github.com/user-attachments/assets/3af7ba94-fda3-4408-a35c-baecad33437f" />
<img width="940" height="388" alt="image" src="https://github.com/user-attachments/assets/7cab88e8-9179-4d13-8eb3-1550a9c32627" />
<img width="940" height="368" alt="image" src="https://github.com/user-attachments/assets/9d2c5b20-641c-465a-8f36-3a97c0a8f423" />
<img width="940" height="369" alt="image" src="https://github.com/user-attachments/assets/0c9f317f-2b87-463c-9dac-8961fb3259d0" />


### Phase 3: Executing & Monitoring Backups
1. **Enabling Protection:** Linked the `VM-Backup` policy to `SRV-01` via the vault’s "Backup" menu 
2. **Manual Trigger:** Performed an immediate "Backup Now" operation to capture the initial system state
3. **Verification:** Tracked the job progress until the `Last Backup Status` transitioned to **Success** 

<img width="940" height="523" alt="image" src="https://github.com/user-attachments/assets/820d5e45-fe4d-4e9e-820c-4183bad993c3" />
<img width="940" height="314" alt="image" src="https://github.com/user-attachments/assets/85884bdd-0651-42dd-9ecc-cc66dbfd2a59" />
<img width="940" height="294" alt="image" src="https://github.com/user-attachments/assets/1b396d05-51f9-45c5-986b-b38cdc03b3bf" />
<img width="940" height="456" alt="image" src="https://github.com/user-attachments/assets/361465cf-9903-41d5-9dab-889f8f10afba" />
<img width="726" height="453" alt="image" src="https://github.com/user-attachments/assets/7160a378-d027-411d-b600-d8af0aad633d" />
<img width="589" height="437" alt="image" src="https://github.com/user-attachments/assets/1ea377ca-cb0b-44d4-8dce-32c7b9e365ee" />
<img width="533" height="509" alt="image" src="https://github.com/user-attachments/assets/2436919d-4d5d-4caa-8286-615e2741b9bf" />
<img width="940" height="274" alt="image" src="https://github.com/user-attachments/assets/2ed081a4-148b-404c-9fa6-0359a2531840" />
<img width="839" height="316" alt="image" src="https://github.com/user-attachments/assets/e2263b6e-2b5b-47db-9b70-c5dbaa0dd84f" />
<img width="940" height="363" alt="image" src="https://github.com/user-attachments/assets/968a03de-c912-43f7-be41-e0c60bb361eb" />
<img width="940" height="157" alt="image" src="https://github.com/user-attachments/assets/7531ed08-b0b6-4458-9329-0200aaccf85d" />

---

## 🔍 Troubleshooting & Lab Notes
**Deployment Failures:** If disk allocation fails, switch the region to `Australia East (Zone 1)`, utilize the `Standard B2ats v2` size, and upgrade the OS disk to `SSD` 
**Cost Management:** Used Small Disk images and Standard HDD storage to stay within Azure Free Tier/Student credits

## 📜 Resources
[Azure Backup Documentation](https://docs.microsoft.com/en-us/azure/backup/) \
[Deleting Recovery Services Vaults](https://docs.microsoft.com/en-us/azure/backup/backup-azure-delete-vault?tabs=portal)
