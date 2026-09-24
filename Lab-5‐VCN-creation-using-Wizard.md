# Create a VCN Using the OCI Wizard

This lab documents the steps used to create a **Virtual Cloud Network (VCN)** through the Oracle Cloud Infrastructure (OCI) Console and create a related policy in the Network compartment.

> **Note:** The appearance of the OCI Console may vary slightly depending on interface updates, permissions and the selected region.

---

## 1. Create the Network Compartment

Create a compartment named **Network** as a child of the required parent compartment.

1. Open the OCI navigation menu.
2. Go to **Identity & Security → Compartments**.
3. Select **Create Compartment**.
4. Enter the compartment name and description.
5. Select the correct parent compartment.
6. Select **Create Compartment**.

![Selecting the parent compartment](https://github.com/user-attachments/assets/2dc40a22-8da5-4c86-974d-564aa699eda9)

*Figure 1 — Selecting the parent compartment.*

![Network child compartment created](https://github.com/user-attachments/assets/d6ff3c76-4bc9-42a3-aa34-ca22a8e3a1a7)

*Figure 2 — Network compartment created under the parent compartment.*

---

## 2. Open the Networking Menu

Open the OCI navigation menu and select **Networking**.

![Opening Networking from the OCI navigation menu](https://github.com/user-attachments/assets/29b8171f-900c-4325-91c2-6dfd5e059248)

*Figure 3 — Opening the Networking service.*

---

## 3. Open Virtual Cloud Networks

Under Networking, select **Virtual Cloud Networks**.

![Selecting Virtual Cloud Networks](https://github.com/user-attachments/assets/2d321aa1-ce8d-4ced-ae05-02fc0ff01720)

*Figure 4 — Opening the Virtual Cloud Networks page.*

> Before continuing, confirm that the correct OCI region and compartment are selected.

---

## 4. Open the Actions Menu

On the Virtual Cloud Networks page, select **Actions**.

![Opening the Actions menu](https://github.com/user-attachments/assets/3995a3d6-ceec-4ec5-916d-adf139541a9f)

*Figure 5 — Opening the Actions menu.*

---

## 5. Start the VCN Wizard

From the Actions menu, select **Start VCN Wizard**.

![Selecting Start VCN Wizard](https://github.com/user-attachments/assets/c63c39f1-3625-487b-aace-ac06f6aa0f08)

*Figure 6 — Selecting Start VCN Wizard.*

---

## 6. Select the VCN Type

Select **Create VCN with Internet Connectivity**.

![Selecting Create VCN with Internet Connectivity](https://github.com/user-attachments/assets/0451d012-c12d-4853-9a34-787a3bbc73b2)

*Figure 7 — Selecting the required VCN creation option.*

---

## 7. Launch the Selected Wizard

After selecting the VCN type, select **Start VCN Wizard**.

![Launching the selected VCN Wizard](https://github.com/user-attachments/assets/34201970-51ba-44e3-89a4-f504e3d81e4b)

*Figure 8 — Launching the VCN Wizard.*

---

## 8. Enter the Basic Information

Complete the Basic Information page using the values required for the lab.

1. Enter the **VCN name**.
2. Select the **Network compartment**.
3. Enter the required VCN IPv4 CIDR block.
4. Enter the required public subnet CIDR block.
5. Enter the required private subnet CIDR block.
6. Review the entered information.
7. Select **Next**.

![Entering the VCN name and selecting the compartment](https://github.com/user-attachments/assets/0f71868e-2cd9-478c-98d8-9931dc58209b)

*Figure 9 — Entering the VCN name and selecting the Network compartment.*

![Entering the VCN IPv4 CIDR information](https://github.com/user-attachments/assets/02d4b656-0445-4dcf-a0a1-8e9e89395508)

*Figure 10 — Entering the VCN IPv4 CIDR information.*

![Entering the public subnet information](https://github.com/user-attachments/assets/deec7508-a5ac-4023-bdad-89712192dd3f)

*Figure 11 — Entering the public subnet information.*

![Entering the private subnet information](https://github.com/user-attachments/assets/07b24bbe-f003-420b-9881-23e0f4413af3)

*Figure 12 — Entering the private subnet information and completing the Basic Information page.*

> Check all names, compartment selections and CIDR values before proceeding.

---

## 9. Review and Create the VCN

Review the information displayed by the wizard. If all details are correct, select **Create**.

![Reviewing the VCN details before creation](https://github.com/user-attachments/assets/1127a34d-04eb-43e1-a946-c4cef7b4895e)

*Figure 13 — Reviewing the VCN details before creation.*

Wait for the OCI workflow to finish before leaving the page.

---

## 10. View the Created VCN

After the creation process is complete, select **View VCN**.

![Selecting View VCN](https://github.com/user-attachments/assets/11a51e54-ee6b-4b82-8ec6-65d83a5e1dda)

*Figure 14 — Opening the newly created VCN.*

---

## 11. Review the VCN Details

On the VCN details page, confirm the following information:

- VCN name
- Lifecycle state
- Compartment
- IPv4 CIDR block
- DNS information displayed by OCI

![Reviewing the created VCN](https://github.com/user-attachments/assets/9fffe962-81c7-432b-9856-3686d9a44f11)

*Figure 15 — Details of the newly created VCN.*

---

## 12. Verify the VCN in the Compartment

Return to the Virtual Cloud Networks page and select the compartment in which the VCN was created.

Confirm that:

- The correct VCN is listed.
- The VCN is in the intended compartment.
- The lifecycle state is **Available**.

![Verifying the VCN in the selected compartment](https://github.com/user-attachments/assets/47f648c6-099c-497e-a4bb-b345d1aed04c)

*Figure 16 — Verifying the VCN from the compartment view.*

---

## 13. Create a Policy in the Network Compartment

Create the required policy for the service in the **Network** compartment.

1. Open **Identity & Security → Policies**.
2. Select the appropriate compartment.
3. Select **Create Policy**.
4. Enter the policy name and description.
5. Enter the policy statement required for the lab.
6. Review the information and select **Create**.

![Creating the policy in the Network compartment](https://github.com/user-attachments/assets/bb087e16-bbf7-4ab9-b76c-555dfc54ec9b)

*Figure 17 — Creating the required policy in the Network compartment.*

---

## 14. Verify the Created Policy

Open the policy details and confirm that the policy was created in the correct compartment with the intended statement.

![Reviewing the created policy](https://github.com/user-attachments/assets/44747cf1-ef79-4a76-95d7-fc79caf92653)

*Figure 18 — Final policy details.*

---

## Lab Validation

- [ ] Network compartment created under the correct parent compartment
- [ ] VCN created in the Network compartment
- [ ] VCN details reviewed
- [ ] VCN visible in the selected compartment
- [ ] VCN lifecycle state confirmed as **Available**
- [ ] Policy created in the intended compartment
- [ ] Policy details verified

