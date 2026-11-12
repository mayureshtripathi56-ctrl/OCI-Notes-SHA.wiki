a) **Remove rule of login SSH and test** 

Step 1- Navigate to the inside page of hub_vcn and open subnets tab

<img width="2391" height="1390" alt="own IP 1" src="https://github.com/user-attachments/assets/acd845e0-cf32-40e9-ad7b-fc63c1a6a337" />

Step 2- In Subnets tab choose right network compartment 

<img width="2615" height="1311" alt="own IP 2" src="https://github.com/user-attachments/assets/2f7a783a-c5b9-4204-9ad2-dd38b0152fff" />

Step 3- Then open public subnet of hub_vcn

<img width="2554" height="1328" alt="own IP 3" src="https://github.com/user-attachments/assets/af8dc01d-17bb-4e1d-89f5-a1e7403c387a" />

Step 4- In public subnet go to security tab

<img width="2595" height="1375" alt="own IP 4" src="https://github.com/user-attachments/assets/5a3ac746-ebaf-41e8-bf0b-5b76d64670f1" />

Step 5- In security go to default list

<img width="2625" height="1187" alt="own IP 5" src="https://github.com/user-attachments/assets/7b36f0d2-c5d5-4c73-b634-b8b17f7e17af" />

Step 6- In Default list open Security rules

<img width="2203" height="922" alt="own IP 6" src="https://github.com/user-attachments/assets/b799aa6c-05fc-47ab-9c07-5faec1e1c6f3" />
 
Step 7- In security List click on three dots in right most side of first ingress rules

<img width="2556" height="1345" alt="own IP 7" src="https://github.com/user-attachments/assets/2fb7ca92-08e1-412e-9c8d-9121c5d446d5" />

Step 8- Now remove the SSH login rule

<img width="2587" height="913" alt="own IP 8" src="https://github.com/user-attachments/assets/59b3f3b5-2894-497c-9eb6-7ced79dbc7ca" />
<img width="2591" height="1184" alt="own IP 9" src="https://github.com/user-attachments/assets/d6197d16-fa5a-40d1-afae-23ad8a504837" />

Step 9- Now login to the bastion server in public subnet of hub_vcn through putty

<img width="2609" height="1122" alt="own IP 10" src="https://github.com/user-attachments/assets/3e4037e2-73e5-4250-8691-e7c3f8a47e49" />

Step 10- Now we find that when we are doing login into the bastion server then we are unable to login

<img width="1341" height="814" alt="own IP 11" src="https://github.com/user-attachments/assets/9c9fa6e5-6cc9-421e-97c6-ef72ac9f059c" />

Step 11- Now we again add the login rule of SSH from port 22 in TCP protocol

<img width="2546" height="665" alt="own IP 12" src="https://github.com/user-attachments/assets/6b9fa72e-0520-4d94-99ff-b63a2539dc2c" />
<img width="2735" height="1375" alt="own IP 13" src="https://github.com/user-attachments/assets/e90e2089-8950-48b8-a47b-5f989aead639" />
<img width="2557" height="1193" alt="own IP 14" src="https://github.com/user-attachments/assets/4d43dac7-9584-446b-8ee2-7d09dec6accd" />

Step 12- Now we login again through putty and find that we are able to login into the bastion server

<img width="1317" height="783" alt="own IP 15" src="https://github.com/user-attachments/assets/e94e509e-f1a4-4d96-a920-4fec22b46a0e" />

b) **Allow SSH only from your own public IP**

Step 1- First obtain your public IP from the website:- **https://www.whatismyip.com/** 

<img width="1670" height="664" alt="own IP 16" src="https://github.com/user-attachments/assets/fcc7e77b-ad28-4cf3-b3f3-d80cb8eab73a" />
<img width="2710" height="1497" alt="own IP 17" src="https://github.com/user-attachments/assets/01f153ea-3f1a-464c-941e-531533f79294" />

**Note:- Public IP of any pc or laptop changes everytime whenever we connect to laptop after shutdown**

Step 2- Now go to ingress rules of default list of public subnet and click on three dots righthand most side of ingress rules to edit the SSH login rule

<img width="2560" height="1185" alt="own IP 18" src="https://github.com/user-attachments/assets/5af0ed8b-d451-4684-8c3b-f73d4b65b0af" />
<img width="2551" height="818" alt="own IP 19" src="https://github.com/user-attachments/assets/f848867d-45ad-4e22-85bf-7c6f7bb4d8c8" />

Step 3- Now a new window opens where we can edit the rule:-

<img width="2735" height="1384" alt="own IP 20" src="https://github.com/user-attachments/assets/9198266e-8c37-4f35-ac4b-353ead3b2a52" />

Step 4 - Now change the CIDR with our public IP-223.191.70.43/32 with TCP protocol and port 22:-

<img width="2185" height="1386" alt="own IP 21" src="https://github.com/user-attachments/assets/63cc8da9-dd54-482c-9748-e05492dcb2af" />

step 5- Now login into bastion server in public subnet of hub_vcn through putty:-

<img width="899" height="833" alt="own IP 22" src="https://github.com/user-attachments/assets/eac6999a-4a57-49a8-9b40-d8b6326c8ec7" />

Step-6- Here we find that we are able to successful login

<img width="1318" height="774" alt="own IP 23" src="https://github.com/user-attachments/assets/c5b1a210-238f-4d96-b725-c748a64b4d2c" />

c) Test a port with Telnet ( And compare it wih Ping )

1st Scenario - Ping from bastion server to amazon server where Source CIDR is set to my public IP on port 22 in TCP protocol and  ICMP(Allowed all) settings.

Step 1- Review the ingress rules

<img width="2554" height="674" alt="telnet 1" src="https://github.com/user-attachments/assets/8c1dc735-36ba-40ab-8638-feb04051d035" />

Step-2 Login to bastion server, Get root access by using "SUDO SU - Root", Now use the ping to connect to amazon server

<img width="1316" height="555" alt="telnet 2" src="https://github.com/user-attachments/assets/827e0006-327f-45ec-a5a2-35d8ac041f91" />
<img width="2605" height="778" alt="telnet 3" src="https://github.com/user-attachments/assets/02462053-a1d0-45af-b251-5fc67dedb985" />

As a result we find that ping is connected.

Step 3- Now connect to amazon server by using Telnet command

<img width="2605" height="778" alt="telnet 3" src="https://github.com/user-attachments/assets/bb4d3ad5-fdc1-488f-87bd-23def8d3a595" />

As a result telnet command fails as it need to be installed in Linux.

Step 4- Install Telnet by using the command mentioned below:-

yum install telnet 



 




