# OCI Security List Lab: SSH Access and Telnet vs Ping Connectivity

This lab demonstrates how OCI security-list rules affect SSH access to a bastion instance and how to test connectivity between servers using **Ping** and **Telnet**.

**Lab environment:** VCN `hub_vcn`; public subnet `public subnet-hub_vcn` (`10.0.0.0/24`); private subnet `private subnet-hub_vcn` (`10.0.1.0/24`); instances `bastion1` (PuTTY hostname `bastion-1`) and `amazonserver`; SSH uses **TCP port 22**. The screenshots show `10.0.0.57` as the private IP reported by `amazonserver`.

> **Scope:** This is a controlled connectivity test. Existing SSH access and security rules are intentionally changed during the exercise. Keep another authorized way to restore SSH before removing a working access rule.

## A. Remove the SSH login rule and test connectivity

**Step 1.** Open `hub_vcn` in the OCI Console and select the **Subnets** tab.

![Open the Subnets tab in hub_vcn](https://github.com/user-attachments/assets/acd845e0-cf32-40e9-ad7b-fc63c1a6a337)

**Step 2.** In the Subnets tab, select the appropriate network compartment.

![Choose the network compartment](https://github.com/user-attachments/assets/2f7a783a-c5b9-4204-9ad2-dd38b0152fff)

**Step 3.** Open the public subnet of `hub_vcn`.

![Open the public subnet](https://github.com/user-attachments/assets/af8dc01d-17bb-4e1d-89f5-a1e7403c387a)

**Step 4.** In the public subnet, select the **Security** tab.

![Open Security in the public subnet](https://github.com/user-attachments/assets/5a3ac746-ebaf-41e8-bf0b-5b76d64670f1)

**Step 5.** Open the default security list associated with the public subnet.

![Select the default security list](https://github.com/user-attachments/assets/7b36f0d2-c5d5-4c73-b634-b8b17f7e17af)

**Step 6.** In the default security list, open **Security rules** to view the ingress and egress rules.

![View security rules](https://github.com/user-attachments/assets/b799aa6c-05fc-47ab-9c07-5faec1e1c6f3)

**Step 7.** Locate the SSH ingress rule and select the three-dot action menu at the right side of that rule.

![Open SSH ingress rule actions](https://github.com/user-attachments/assets/2fb7ca92-08e1-412e-9c8d-9121c5d446d5)

**Step 8.** Select **Remove** and confirm the removal of the SSH login rule.

![Remove the SSH ingress rule](https://github.com/user-attachments/assets/59b3f3b5-2894-497c-9eb6-7ced79dbc7ca)

![Confirm removal of the SSH ingress rule](https://github.com/user-attachments/assets/d6197d16-fa5a-40d1-afae-23ad8a504837)

**Step 9.** Open PuTTY and try to connect to the bastion server in the public subnet using its public IP address.

![Try logging in to bastion from PuTTY](https://github.com/user-attachments/assets/3e4037e2-73e5-4250-8691-e7c3f8a47e49)

**Step 10.** Observe the result. The new PuTTY connection cannot be established after the SSH ingress rule is removed.

![New SSH login attempt fails](https://github.com/user-attachments/assets/9c9fa6e5-6cc9-421e-97c6-ef72ac9f059c)

**Step 11.** Add the SSH ingress rule again, selecting **TCP** and destination port **22**. Use the appropriate source CIDR for the authorized client.

![Add SSH ingress rule](https://github.com/user-attachments/assets/6b9fa72e-0520-4d94-99ff-b63a2539dc2c)

![Configure TCP destination port 22](https://github.com/user-attachments/assets/e90e2089-8950-48b8-a47b-5f989aead639)

![Review the restored SSH ingress rule](https://github.com/user-attachments/assets/4d43dac7-9584-446b-8ee2-7d09dec6accd)

**Step 12.** Attempt the PuTTY login again. The SSH connection to the bastion server succeeds after the permitted rule is restored.

![PuTTY login succeeds after restoring SSH](https://github.com/user-attachments/assets/e94e509e-f1a4-4d96-a920-4fec22b46a0e)

**Observation:** Removing the matching ingress rule blocks a new SSH login in this lab. Restoring the TCP/22 ingress rule permits the login again.

## B. Allow SSH only from a specific public IP address

**Step 1.** Find the public IP address of the computer being used to connect to OCI. In the lab, the website [WhatIsMyIP](https://www.whatismyip.com/) is used.

![Open WhatIsMyIP to find client public IP](https://github.com/user-attachments/assets/fcc7e77b-ad28-4cf3-b3f3-d80cb8eab73a)

![Read client public IP address](https://github.com/user-attachments/assets/01f153ea-3f1a-464c-941e-531533f79294)

**Note:** A home or mobile-network public IP address *may* change after reconnection or when the ISP changes the assignment. It does not necessarily change after every shutdown. Check the current public IP before applying a restrictive `/32` rule.

**Step 2.** Return to the ingress rules of the default security list associated with the public subnet. Open the action menu on the SSH ingress rule and select **Edit**.

![Open public-subnet SSH ingress rule](https://github.com/user-attachments/assets/5af0ed8b-d451-4684-8c3b-f73d4b65b0af)

![Select Edit for SSH ingress rule](https://github.com/user-attachments/assets/f848867d-45ad-4e22-85bf-7c6f7bb4d8c8)

**Step 3.** Review the **Edit Ingress Rule** window.

![Edit Ingress Rule form](https://github.com/user-attachments/assets/9198266e-8c37-4f35-ac4b-353ead3b2a52)

**Step 4.** Replace the source CIDR with the client public IP and append `/32`. In the recorded example, enter `223.191.70.43/32`, select **TCP**, keep destination port **22**, and save changes.

![Configure 223.191.70.43/32 TCP port 22](https://github.com/user-attachments/assets/63cc8da9-dd54-482c-9748-e05492dcb2af)

**Step 5.** Open PuTTY and attempt a new SSH connection to the bastion server in the public subnet.

![Open a new PuTTY session to bastion](https://github.com/user-attachments/assets/eac6999a-4a57-49a8-9b40-d8b6326c8ec7)

**Step 6.** Verify that the SSH login succeeds from the permitted public IP.

![SSH login succeeds from allowed public IP](https://github.com/user-attachments/assets/c5b1a210-238f-4d96-b725-c748a64b4d2c)

**Observation:** The `/32` CIDR identifies one IPv4 address. SSH is allowed only from that source by this rule; other security lists, NSGs, or host firewall settings may also affect access.

## C. Test a TCP port using Telnet and compare it with Ping

**Purpose:** `ping` tests ICMP reachability, whereas `telnet <IP> <port>` attempts a TCP connection to a specific destination port. A successful Ping does not by itself prove that TCP port 22 is reachable.

### Scenario 1 — Ping succeeds but Telnet does not connect

In the initial condition, the bastion SSH login rule is restricted to the current public client IP on **TCP/22**, and an ingress ICMP rule allows the demonstrated Ping traffic.

**Step 1.** Review the ingress rules shown in the console.

![Review the original SSH and ICMP ingress rules](https://github.com/user-attachments/assets/8c1dc735-36ba-40ab-8638-feb04051d035)

**Step 2.** Connect to `bastion1` using PuTTY. Use the instance public IP address and SSH port 22, then obtain root access. From the bastion, Ping the Amazon server at `10.0.0.57`.

![Bastion and Amazon instance details and PuTTY SSH connection](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-01.png)

```bash
sudo su - root
ping 10.0.0.57
```

![Login to bastion and begin connectivity test](https://github.com/user-attachments/assets/827e0006-327f-45ec-a5a2-35d8ac041f91)

![Initial command-line Ping/Telnet checks](https://github.com/user-attachments/assets/02462053-a1d0-45af-b251-5fc67dedb985)

**Observed result:** Ping receives replies from `10.0.0.57`.

**Step 3.** Try connecting from the bastion to the Amazon server using Telnet.

```bash
telnet 10.0.0.57 22
```

![Initial Telnet attempt before installation or configuration](https://github.com/user-attachments/assets/bb4d3ad5-fdc1-488f-87bd-23def8d3a595)

If the command is unavailable on Linux, install the Telnet client before interpreting this as a network failure.

**Step 4.** Install or verify the Telnet client using one of the commands below:

```bash
yum install telnet
# or
sudo dnf install -y telnet
```

![Terminal shows telnet installation check: already installed](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-02.png)

In the captured output, the `dnf` command reports **“already installed”**, so no new package installation was necessary in that session.

**Step 5.** With Telnet available, test TCP port 22 on `10.0.0.57`. In this scenario the egress rule is set to destination `0.0.0.0/0` and **All Protocols**.

```bash
telnet 10.0.0.57 22
```

![Telnet remains at Trying 10.0.0.57](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-03.png)

![Ping receives responses while the Telnet attempt is not connected](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-04.png)

**Observed result:** Ping succeeds, but the Telnet attempt remains at `Trying 10.0.0.57...` without reaching `Connected`. The screenshots establish different results for ICMP and TCP/22; they do not alone identify which security rule or host setting caused the TCP connection to fail.

### Scenario 2 — Configure the ingress and egress rules, then retest

The lab next reviews the public-subnet rules and edits the private-subnet security list. It uses **`10.0.0.0/24`** for the TCP/22 source CIDR and keeps a stateful egress rule allowing **`0.0.0.0/0` / All Protocols**. The test then shows a successful Telnet connection.

**Step 1. Public subnet of the bastion — ingress rule.** Open the ingress rules and add the demonstrated TCP rule with source `10.0.0.0/24` and destination port `22`.

![Open Add Ingress Rules in the public subnet](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-05.png)

![Enter source 10.0.0.0/24, TCP, destination port 22](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-06.png)

**Step 2. Public subnet of the bastion — egress rule.** Verify the existing stateful egress setting of destination `0.0.0.0/0` with **All Protocols**.

![Stateful egress allows all protocols to 0.0.0.0/0](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-07.png)

**Step 3. Private-subnet security list.** In `hub_vcn`, open the **Subnets** tab, select `private subnet-hub_vcn`, then open **Security** and the security list associated with this subnet.

![Navigate to private subnet-hub_vcn](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-08.png)

![Open the private subnet Security tab](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-09.png)

![Choose the private subnet security list](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-10.png)

![Review existing ingress rules on the private-subnet security list](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-11.png)

**Step 4. Edit the TCP/22 ingress rule.** Open the three-dot menu of the first ingress rule, select **Edit**, change the source CIDR to `10.0.0.0/24`, keep protocol **TCP** and destination port **22**, and save.

![Open the three-dot menu on the SSH ingress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-12.png)

![Choose Edit for TCP SSH rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-13.png)

![Save ingress TCP port 22 with source 10.0.0.0/24](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-14.png)

![Verify source CIDR 10.0.0.0/24 after editing](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-15.png)

**Step 5. Retest with Telnet.** From the bastion server, run:

```bash
telnet 10.0.0.57 22
```

![Telnet confirms TCP connection to 10.0.0.57 port 22](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-16.png)

**Observed result:** The terminal displays `Connected to 10.0.0.57.` followed by an `SSH-2.0-OpenSSH_9.9` banner. This confirms the TCP connection to the server’s SSH service; Telnet itself is not being used as the SSH login method.

### Scenario 3 — Remove the private-subnet TCP/22 rule and test again

**Step 1.** Return to the ingress rules of the security list for `private subnet-hub_vcn`, select the three-dot menu on the `10.0.0.0/24` TCP/22 rule, select **Remove**, and confirm.

![Select the private-subnet TCP 22 ingress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-17.png)

![Choose Remove for the TCP 22 rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-18.png)

![Confirm removal of the 10.0.0.0/24 ingress rule](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-19.png)

**Step 2.** From the bastion server, test the Amazon server again using Telnet:

```bash
telnet 10.0.0.57 22
```

![Final screenshot: Telnet to 10.0.0.57 port 22 still connects](https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/telnet-test-20.png)

**Observed result:** The final screenshot still shows **`Connected to 10.0.0.57.`** after the documented removal step. 

**Interpretation:** A stateful public-subnet egress rule permits the bastion to initiate outbound traffic and allows returning packets for tracked connections; it does **not**, by itself, authorize a new inbound TCP/22 connection at the destination. The successful connection after removal should be treated as an observation, not as proof that the public-subnet egress rule bypasses the removed destination ingress rule.




