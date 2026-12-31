# AWS SimuLearn: Networking Concepts
## Clearn
<img width="1076" height="635" alt="image" src="https://github.com/user-attachments/assets/2aeb1608-6afe-48fa-97af-3e20b8d4f7bf" />

<img width="1023" height="621" alt="image" src="https://github.com/user-attachments/assets/41b81773-4e9d-4aaf-b2f5-6a95ddf810a9" />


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

##### Virtual Private Cloud
- On AWS, by default, VPCs are not configured with internet connectivity. When you create a new VPC, you have the option to enable internet access for all or part of the VPC. This way, you can customize your network security configuration according to your requirements.
- Configure VPC networking components, including routing tables, an internet gateway, and security groups, to enable secure internet connectivity.  



<br>
<br>

## Practice
#### Concept
In this practice lab, you will:
- Explore the components that comprise a virtual private cloud (VPC).
- Configure a route table attached to a subnet within a VPC.
- Configure a route table to direct internet-bound traffic to the internet gateway.
- Configure inbound rules within a security group to control access.

#### Practice Lab Goals
- Explore the components that comprise a virtual private cloud (VPC).
- Configure a route table attached to a subnet within a VPC.
- Configure an internet gateway inside a VPC.
- Configure inbound rules within a security group to control access.

<img width="1014" height="561" alt="image" src="https://github.com/user-attachments/assets/715654ae-b69f-403a-a19e-6e065a689567" />

- **Step 1**  
  1.Review the practice lab tasks in the Concept section.  
  2.Click Start Lab or Open AWS Console to begin.  
  3.Follow the lab instructions carefully, and use the arrows to navigate between steps.  
  AWS services not used in this lab are disabled in the lab environment. In addition, the capabilities of the services used in this lab are limited to what the lab requires.

- **Step 2**  
  1.On the top navigation bar, review the Region selector to confirm that the Region is set to N. Virginia (us-east-1).  
  2.In the Services search box, type: ec2  
  3.In the search results, under Services, click EC2.  
  4.Go to the next step.  

  <img width="580" height="278" alt="image" src="https://github.com/user-attachments/assets/49997077-f56b-4bd1-8577-54ba6b96cd27" />

- **Step 3**  
  1.In the left navigation pane, click Instances.  
  2.In the Instances section, choose the checkbox to select the Web Server instance.  
  3.Below that section, on the Details tab, under Public IPv4 address, click the copy icon to copy the provided address.  
  - The public IP addresses in your practice lab will not match what is displayed in the screenshot examples.
  
  4.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/320e865a-95da-4a35-9737-6555cec4e49d" />

- **Step 4**  
  1.In a new browser tab (or window) address bar, paste the IP address that you just copied and press Enter.  
  - After about a minute, a site timeout message should appear.
  
  2.To solve this issue, return to the Amazon EC2 console browser tab (not shown).  
  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/ca4e76a8-c114-4a87-a4ef-1f46070dd422" />

- **Step 5**  
  1.Review to confirm that the Web Server instance is still selected.  
  2.Click the Networking tab.  
  3.Review the Public and Private IPv4 addresses.  
  4.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/0c0138c4-987f-4e51-be30-6ce5f14ff1e8" />

- **Step 6**  
  1.Under Subnet ID, click the provided ID.  
  -The subnet ID opens the Amazon VPC console in a new browser tab (or window).  
  2.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/ca87cb51-e13d-453f-982e-4ccdd7927b61" />

- **Step 7**  
  1.In the Subnets section, choose WebServerSubnet.  
  2.Below that section, click the Route table tab.  
  3.Next to Route table, click the link name that contains RouteTable2.  
  4.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/24ca8831-fa7e-409f-9b7c-c05ab73acef7" />

- **Step 8**  
  1.In the Route tables section, choose RouteTable2.  
  2.Below that section, click the Routes tab.  
  3.Review the two route table entries.  
  - One route sends local traffic to the local network only. The other route sends all other traffic to the internet through a NAT gateway.

  4.Click Edit routes.  
  5.Go to the next step.  
    
  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/6bebf31a-e4f8-4c4b-9af5-22df83dac3ad" />

- **Step 9**  
  1.To delete the NAT gateway from the route table, click Remove.  
  - By removing this route, the instances in this subnet can no longer connect to external services.  

  2.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/6a7ac9d6-8a81-42b0-9144-94bc82c56658" />

- **Step 10**  
  1.Click Add route.  
  2.For Destination, on the dropdown list, choose 0.0.0.0/0.  
  3.For Target, choose Internet Gateway.  
  4.Below that, choose igw-xxxxxxx.  
  5.Click Save changes.  
  6.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/037fda87-ff4d-415d-8c6d-f6a643fd1c5f" />

- **Step 11**  
  1.On the Routes tab, under Target, review the new internet gateway association.  
  - The subnet is now reachable from the internet.  

  2.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/de809143-e0a9-473d-9216-84f347aa3f11" />

- **Step 12**  
  1.In the other browser tab, return to the Instances page on the Amazon EC2 console.  
  2.Choose the checkbox to select the Web Server instance.  
  3.Click the Security tab.  
  4.Under Security groups, click the group WebServerSecurityGroup.  
  5.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/3172bdbe-9566-42a6-af69-02c7a8d19e85" />

- **Step 13**  
  1.In the Details section, review the security group details.  
  2.On the Inbound rules tab, click Edit inbound rules.  
  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/9bc130ba-a8f3-441a-8660-d36e64020b17" />

- **Step 14**  
  1.Click Add rule.
  2.Go to the next step.

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/1f2d8eca-571b-4971-bbb4-9c48d3298d6a" />

- **Step 15**  
  1.For Type, on the dropdown list, scroll down to see the various available predefined protocols.  
  - Note the MYSQL/Aurora protocol, which you must use in the upcoming DIY section of this solution.  

  2.Choose HTTP.  
  - Make sure you did not choose HTTPS.  

  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/565ab5c0-10aa-4769-bd82-d72646c1fef0" />

- **Step 16**  
  1.For Source, choose Anywhere-IPv4.  
  - In the upcoming DIY section, you must use the Source search box to find the needed security group.  
  - Note the recommended setting in the warning alert (not shown).  

  2.Click Save rules.  
  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/3b772f65-f1f5-4ca8-96cb-9dc2ca41bd80" />

- **Step 17**  
  1.In the success alert, review the message.  
  2.On the tab ribbon, click Outbound rules.  
  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/f616efae-7298-401a-b359-4690871e6742" />

- **Step 18**  
  1.Review to see that existing outbound rules exist that allow traffic on port 80, 443, and 3306.  
  - MySQL databases typically use port 3306.  


  2.Click Edit outbound rules.  
  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/1ab48548-00d4-467f-b03e-05bff2d53160" />

- **Step 19**  
  1.Click Add rule.  
  2.For Type, choose All traffic.  
  3.For Destination, choose 0.0.0.0/0.  
  4.Click Save rules.  
  5.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/2151f546-3a90-4ae8-a941-5ed45ba5a5da" />

- **Step 20**  
  1.In the success alert, review the message.  
  2.In the left navigation pane, click Instances.  
  3.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/b97278d3-63b4-4306-a409-42a09c234390" />

- **Step 21**  
  1.In the Instances section, choose the checkbox to select the Web Server instance.  
  2.Below that section, click the Networking tab.  
  3.Under Public IPv4 address, click the copy icon to copy the provided address.  
  - The page will not load if you click the open address text link.

  4.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/dcbb9daa-de60-4bd4-846d-8b1a390fa77e" />

- **Step 22**  
  1.In a new browser tab (or window) address bar, paste the instance IP address that you just copied and press Enter.  
  - Make sure you use HTTP, not HTTPS.  
  - The address will look like an IP address (for example: http://11.22.33.44).

  2.Review the diagram that loads from the public IP address.  
  3.Review the connection from the internet to the web server.  
  - A connection should be established.

  4.Review the connection from the web server to the database (DB server).  
  - The connection should display as failed.

  5.Go to the next step.  

  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/f166cd4b-a99b-44f9-8eca-1a01a4565a79" />

- **Step 23**  
  1.Congratulations! You've completed the Practice section. Go to the DIY section to complete the solution.

  <img width="2232" height="1440" alt="image" src="https://github.com/user-attachments/assets/3226359c-cac8-4a25-98be-788a2b5236b1" />


 <img width="1049" height="464" alt="image" src="https://github.com/user-attachments/assets/c9ca0be7-8364-4d65-88a4-da3df0b7af8b" />

































