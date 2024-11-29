Welcome to the aws-infra wiki!
We are using a modular approach to deploy our infra using code in terraform.
The project uses following modules:
# Network
![image](https://github.com/user-attachments/assets/366f43eb-f307-459e-9207-9fd3a774e951)
[here](https://github.com/g4ze/aws-infra/blob/78b3d940c10711db2e28f716b141659ba20adb7b/modules/network) as you can see the network module itself uses several other modules and resiurces to encapsulate everything required into one single partent module. This helps us keeping the code concise and organised, in my opinion.
It contains Nat and VPC sub modules.

