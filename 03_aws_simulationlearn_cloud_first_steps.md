# AWS SimuLearn: Cloud First Steps

## Learn
[AWS SimuLearn: Cloud First Steps](https://skillbuilder.aws/learn/W94AYNMYDS/aws-simulearn-cloud-first-steps/)  

#### Objectives
- Analyze the benefits of the AWS Global Infrastructure.
- Compare AWS Regions and Availability Zones.
- Implement Amazon EC2 instances across multiple Availability Zones for high availability.

#### AWS Services
Amazon Elastic Compute Cloud (Amazon EC2)

<img width="1130" height="676" alt="image" src="https://github.com/user-attachments/assets/d4ee165e-5e7a-40d6-8b30-beda7777f9a7" />

<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/26ae3051-fb73-475d-a7c3-57b47371e624" />
<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/7f1f3612-0bcf-4ebe-8a15-e6b5064b48df" />
<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/dbd03769-a4d2-4980-bfcb-70c91eb2624e" />
<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/458224e3-b66f-4281-a0eb-0f2a5fee94c5" />
<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/7880a904-fe52-485b-a2fd-a7118327c8b4" />
<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/dbf2087b-9c72-4ae3-a512-7d3f5fb83fa0" />

<br>

## Practice
<img width="1072" height="599" alt="image" src="https://github.com/user-attachments/assets/cf6d46c7-814e-489b-8bfc-0de5c2b6f80d" />

- **Step 1:**  
  1.Review the practice lab tasks in the Concept section.  
  2.Click Start Lab or Open AWS Console to begin.  
  3.Follow the lab instructions carefully, and use the arrows to navigate between steps.  
  AWS services not used in this lab are disabled in the lab environment. In addition, the capabilities of the services used in this lab are limited to what the lab requires.  

- **Step 2:**  
  1.On the top navigation bar, review the Region selector to confirm that the Region is set to N. Virginia (us-east-1).  
  2.In the Services search box, type: s3  
  3.In the search results, under Services, click S3.  
  4.Go to the next step.  
  <img width="619" height="132" alt="image" src="https://github.com/user-attachments/assets/e9b3e8df-c54b-4d79-aaf6-156355f5c789" />

- **Step 3:**  
  1.On the General purpose buckets tab, click the bucket name that starts with cloud-first-steps-.  
  2.Go to the next step.  
  <img width="543" height="162" alt="image" src="https://github.com/user-attachments/assets/f73df50e-c365-425f-af41-39117e094b40" />

- **Step 4:**  
  1.On the Objects tab, choose the checkbox to select the user-data.txt file.  
  2.Click Open.  
  The file opens in a new browser tab (or window).  
  3.Go to the next step.  
  <img width="539" height="316" alt="image" src="https://github.com/user-attachments/assets/d5601c63-6148-42ac-b18e-3f52d395eac6" />

- **Step 5:**  
  1.In the new browser tab, review the file contents.  
  - This script installs a web server that displays instance information on port 80.  
  - Note that the code block in your file might be longer than what is displayed in the screenshot example.  
  2.Go to the next step.  
  <img width="761" height="287" alt="image" src="https://github.com/user-attachments/assets/1c6811b5-6501-43d3-b35a-66ec50ef52e0" />

- **Step 6:**  
  1.In the other browser tab, return to the Objects tab on the Amazon S3 console.  
  2.To save the user-data.txt file to your device, click Download.  
  3.Go to the next step.  
  <img width="564" height="382" alt="image" src="https://github.com/user-attachments/assets/13c5d606-4bff-4951-9071-13ea2f2eac42" />

- **Step 7:**    
  1.In the top navigation bar search box, type: ec2  
  2.In the search results, under Services, click EC2.  
  3.Go to the next step.  
  <img width="624" height="180" alt="image" src="https://github.com/user-attachments/assets/e2a76019-d69e-41e8-9b7d-52107941c2d6" />

- **Step 8:**  
  1.On the Dashboard, click Launch instance.  
  2.Go to the next step.  
  <img width="579" height="164" alt="image" src="https://github.com/user-attachments/assets/e6ee994d-4bce-41cd-9708-72fe288fdee7" />

- **Step 9:**  
  1.In the Name and tags section, for Name, type a name that you like, such as webserver01.  
  2.In the Application and OS Images section, under Quick Start, choose Amazon Linux.  
  3.Go to the next step.  
  <img width="580" height="394" alt="image" src="https://github.com/user-attachments/assets/77793e55-a57f-4864-b9f7-4ace03e68ac9" />

- **Step 10:**  
  1.For Amazon Machine Image (AMI), on the dropdown list, keep or choose Amazon Linux 2023 kernel-6.1 AMI.  
  2.For Instance type, click Compare instance types.  
  3.Go to the next step.  
  <img width="749" height="394" alt="image" src="https://github.com/user-attachments/assets/abd29193-fd5d-433c-877f-0539d19caaa6" />

- **Step 11:**  
  1.In the Instance types section, review the available instances and their associated resources.
  2.Choose the t3.micro instance type.
  3.Click Get advice.
  4.Go to the next step.
  <img width="751" height="435" alt="image" src="https://github.com/user-attachments/assets/1bc9d011-6cb4-4de7-84f9-8bba9293fd97" />

- **Step 12:**  
  1.To see instance type and family recommendations for various workloads, in the pop-up box, review the different instance type requirements.  
  - You can use the dropdown lists to experiment with different requirements, clicking Get instance type advice for each new requirement.  
  2.When finished, close the pop-up box.  
  3.At the bottom of the page, click Select instance type.  
  4.Go to the next step.  
  <img width="743" height="393" alt="image" src="https://github.com/user-attachments/assets/5ce0c089-257e-4f26-a0e6-272fd0691959" />

- **Step 13:**  
  1.Review to confirm that the t3.micro instance type is selected.  
  2.For Key pair name, choose Proceed without a key pair.  
  3.In the Network settings section, click Edit.  
  4.Go to the next step.  
  <img width="728" height="423" alt="image" src="https://github.com/user-attachments/assets/fd8387cf-a505-40a2-b644-2541133afed6" />

- **Step 14:**  
  1.For VPC, choose cloud-first-steps/LabVpc.  
  - Your solution will fail if you do not choose this VPC.  
  2.For Subnet, choose the subnet in the us-east-1a Availability Zone.  
  - Note the AZ choices on the dropdown list. In the upcoming DIY section of this solution, you must choose the subnet in the other AZ.  
  3.Go to the next step.  
  <img width="615" height="281" alt="image" src="https://github.com/user-attachments/assets/2cf162a2-e49a-4610-a1af-533c1ffd654b" />

- **Step 15:**  
  1.For Security group name, type: **Lab-SG**  
  2.For Description, type: **HTTP Security Group**  
  3.For Type, choose HTTP.  
  4.In the warning alert, review the message.  
  - Port 80 (HTTP) is accessible from the internet. While web servers need public access, security group rules should be as restrictive as possible.  
  5.Go to the next step.  
  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/310ba6cd-9dbd-41ba-a9a8-2c06c869b9c1" />

- **Step 16:**  
  1.In the Configure storage section, keep the default selection of an 8 GiB gp3 volume.  
  2.Click to expand Advanced details.  
  3.Go to the next step.  
  <img width="537" height="344" alt="image" src="https://github.com/user-attachments/assets/d2af3e34-60b3-4fe8-93a0-1e956a53287a" />

- **Step 17:**  
  1.For User data, click Choose file.  
  2.In the pop-up box (not shown), choose the user-data.txt file that you downloaded to your device in an earlier step, and then review the file contents.  
  3.Go to the next step.  
  <img width="537" height="344" alt="image" src="https://github.com/user-attachments/assets/bf5c487c-406f-44a9-97f0-693e5df47943" />

- **Step 18:**  
  1.Review the Summary section.  
  - When your browser is fully expanded, this section floats on the right side.  
  2.Click Launch instance.  
  3.Go to the next step.  
  <img width="723" height="406" alt="image" src="https://github.com/user-attachments/assets/aecf4516-341c-427c-843e-a2658170ab4e" />

- **Step 19:**  
  1.In the success alert, review the message.  
  2.Go to the next step.  
  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/ccb9d3c4-8653-4235-a403-2fa0d46b3139" />

- **Step 20:**  
  1.At the bottom of the page, click View all instances.
  2.Go to the next step.
  <img width="723" height="166" alt="image" src="https://github.com/user-attachments/assets/69aa5d7a-18fe-464a-9bb5-3ddea4189095" />

- **Step 21:**  
  1.In the Instances section, choose the checkbox to select the available EC2 instance.  
  2.Wait 2–3 minutes, and then click the section's refresh icon.  
  3.Under Instance state, review to confirm that the instance is now running.  
  - The change from Pending to Running might take several minutes, and you might need to refresh several times.  
  4.For the running instance, on the Details tab, under Public IPv4 DNS, click the copy icon to copy the provided address.  
  - Do not click the "open address" link.  
  5.Go to the next step.  
  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/2c84206d-d6f5-4304-8ca3-4e23f5d7cf60" />

- **Step 22:**  
  1.In a new browser tab (or window) address bar, type: **http://**  
  2.Next to http://, paste the DNS address that you just copied and press Enter.  
  3.On the page, review the details about your instance.  
  - If you see a connection timeout message when opening the webpage, check that the address begins with http:// and not https://. (http://ec2-3-90-212-232.compute-1.amazonaws.com/)  
  - The public DNS and the security group are used to access the instance details that appear on the webpage. The public DNS record translates a domain name to an IP address. The record informs the browser which server to connect to.  
  4.Go to the next step.  
  <img width="1147" height="740" alt="image" src="https://github.com/user-attachments/assets/21eedaff-521c-4ed6-8a8e-f80b94410396" />

- **Step 23:**  
  Congratulations! You've completed the Practice section. Go to the DIY section to complete the solution.
  <img width="723" height="341" alt="image" src="https://github.com/user-attachments/assets/6a9e618c-0a16-4f8e-8acc-81a6bf35eac1" />


