# AWS SimuLearn: Networking Concepts

<img width="1076" height="635" alt="image" src="https://github.com/user-attachments/assets/2aeb1608-6afe-48fa-97af-3e20b8d4f7bf" />

<img width="1023" height="621" alt="image" src="https://github.com/user-attachments/assets/41b81773-4e9d-4aaf-b2f5-6a95ddf810a9" />


##### Virtual Private Cloud
- On AWS, by default, VPCs are not configured with internet connectivity. When you create a new VPC, you have the option to enable internet access for all or part of the VPC. This way, you can customize your network security configuration according to your requirements.
- Configure VPC networking components, including routing tables, an internet gateway, and security groups, to enable secure internet connectivity.  

- **Step 1**
  This solution demonstrates a network architecture that restricts internet traffic to designated public AWS resources.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/07ac0948-85d3-4371-ae45-163218dc0c5f" />

- **Step 2**  
  The architecture deploys web and database servers within a virtual private cloud (VPC), providing a logically isolated network environment in the AWS Cloud.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/ba4b32f2-7b71-4a08-83ac-68de4d1ba243" />

- **Step 3**  
  A web server with a public IP address resides in a public subnet, enabling internet accessibility.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/64e37371-cce8-48e4-94eb-3bded075b7bb" />

- **Step 4**  
  The web server's security group permits HTTP traffic through port 80.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/199eb44e-75c3-4bfa-93f7-c3c3404bf733" />

- **Step 5**  
  The VPC route table directs internet traffic through an internet gateway exclusively to the public subnet.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/4cd083ee-5fd9-4365-8d01-e9e0331eb72f" />

- **Step 6**  
  A database server operates in a private subnet, isolated from direct internet access through route table configuration.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/80d0ef32-3366-4d06-b5dc-9b234447da08" />

- **Step 7**  
  Database connectivity requires security group configuration permitting web server access through port 3306.  
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/6f489e33-2065-4351-83fb-e699814e28d1" />










































