# Backend procedure of sending file and folders from server to the bucket through Putty
** Files are always sent in zip format from the server to the bucket.

##**Procedure of sending files and folders to the bucket in OCI console from bastion 1 server in Linux terminal **

Step 1- Login to bastion 1 server through putty:-

<img width="1318" height="791" alt="objstoragebckend1" src="https://github.com/user-attachments/assets/119c50dc-2974-4cbb-a073-42d5f8dc448e" />

Step -2 Create directory named scripts
<img width="1318" height="791" alt="objstoragebckend1" src="https://github.com/user-attachments/assets/8224b230-39aa-4ea4-98b6-f4e31a5b8b4e" />
Create a file inside it and name it as random.txt.
<img width="1318" height="791" alt="objstoragebckend1" src="https://github.com/user-attachments/assets/48af2a96-413d-4a05-bf1f-419b11b0b81c" />

Step-3- Convert it in zip format using below mentioned command:-
"tar -cvf scripts22112026.tar scripts"
*Files are always saved with the date of creation or update.

Step-4- Two folders wit date as 22nd NOV`26 & 23rd NOV`26 are converted into zip:-
 
<img width="1318" height="784" alt="objstoragebckend4" src="https://github.com/user-attachments/assets/cdacc26d-4ad5-40f4-996e-277cc036c417" />
  
Note:- We use OCI cli tool to send the file from linux terminal in server to bucket in oci console

Step-5- Now we run this command to send the file-scripts22112026.tar to bucket named sample-bucket.

<img width="1517" height="1285" alt="objstoragebckend5" src="https://github.com/user-attachments/assets/f3911c8a-dd24-4497-ab2e-3c5845c7722a" />

Step-6 - Since the above command does not exist , so we need to install the oci tool using following procedure:-

1.Use this command:- sudo dnf install python3



-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvig2BB3p2/Cq9oEWiGTr
UJaBLgALLrbT4xlzpTRhvwfxQSku+4QzjqWMAlhliE/EXDhQJGxZs4bFF/aAzlaI
sTFCZWezOBR8D4TdUc/4j/WRXcr7VVZqxEjzr2Zme6DkZZXhCAYUwIjFpdrP7dfJ
MlslvYW4Zj0NElPXqwyQr1tU3IlcuD2iWjQB5Bnbb91Rtx5NtXTZAoQa4xPzh7kD
exlLUZizkuLxl7VZBpt1ohrnnI6aO52dsM/oASG28AGpKLFT6HwidNFVMJphn6uB
Fen6D1BbA3vzMK0B5WAxDL0mIkkI0siZ+Xya+7MBxsFv5UB0wyyf1ykbHLghPHWh
XQIDAQAB
-----END PUBLIC KEY-----


[DEFAULT]
user=ocid1.user.oc1..aaaaaaaans56lhsh6jmmwwnkpyfubfkrt5xfoihhng5tretk4uoq37i3uthq
fingerprint=5c:d9:4f:a9:f2:0b:12:04:48:38:05:42:97:76:44:eb
tenancy=ocid1.tenancy.oc1..aaaaaaaam574jff5fhww3zs46nvxzzr6m25pkpem3pepkcn53dmett77mbeq
region=us-ashburn-1
key_file=<path to your private keyfile> # TODO