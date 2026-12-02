# AWS-LOAD-BALANCER
# EX 6B AWS LOAD BALANCER
## NAME: SATHISH H
## REG NUMBER: 212225240142
## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.
### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT
<img width="960" height="564" alt="Screenshot 2026-12-02 155822" src="https://github.com/user-attachments/assets/2c1d5e78-88e1-487f-be92-6e3328eaa733" />
<img width="960" height="564" alt="Screenshot 2026-12-02 155243" src="https://github.com/user-attachments/assets/c77c71ca-a4ae-4ebc-af8e-073f52c13429" />
<img width="960" height="564" alt="Screenshot 2026-12-02 155033" src="https://github.com/user-attachments/assets/a9bb7294-ae4a-4555-ac8b-d1e2779e482e" />
<img width="960" height="564" alt="Screenshot 2026-12-02 154811" src="https://github.com/user-attachments/assets/bbe2c179-b033-4572-a095-cc3644beddd3" />
<img width="960" height="564" alt="Screenshot 2026-11-30 153445" src="https://github.com/user-attachments/assets/dc2da948-f65e-4932-acb5-eedaecd6a55e" />
<img width="960" height="564" alt="Screenshot 2026-11-30 153432" src="https://github.com/user-attachments/assets/2869e624-8fb3-4276-86e9-cb82dc18299c" />
<img width="960" height="564" alt="Screenshot 2026-11-30 152823" src="https://github.com/user-attachments/assets/8cf1fd13-1187-4e05-a78a-d6361203ac71" />
<img width="960" height="600" alt="Screenshot 2026-11-25 155926" src="https://github.com/user-attachments/assets/1e55969b-57ae-4e4a-be7e-c500d746a83d" />
<img width="960" height="564" alt="Screenshot 2026-12-02 162011" src="https://github.com/user-attachments/assets/12b024e2-4c24-457e-b22e-b46aaf9b8a7b" />
<img width="960" height="564" alt="Screenshot 2026-12-02 161802" src="https://github.com/user-attachments/assets/42840637-f639-4957-9079-3f705c6767e8" />
<img width="960" height="564" alt="Screenshot 2026-12-02 161731" src="https://github.com/user-attachments/assets/c89c375c-69a1-47ee-b247-6baedd1cdf05" />
<img width="960" height="564" alt="Screenshot 2026-12-02 161245" src="https://github.com/user-attachments/assets/0d733b53-1b7f-4340-a9b3-eac24946689b" />
<img width="960" height="564" alt="Screenshot 2026-12-02 161006" src="https://github.com/user-attachments/assets/9e5d90cf-3619-462e-92e4-3f00d5c73e32" />
<img width="960" height="564" alt="Screenshot 2026-12-02 160853" src="https://github.com/user-attachments/assets/0437ac81-a17c-4ab7-bdc3-b6763bc8899b" />
<img width="960" height="564" alt="Screenshot 2026-12-02 160809" src="https://github.com/user-attachments/assets/5eee5db8-8384-4cf1-b28b-e9f0c2a99645" />
<img width="960" height="564" alt="Screenshot 2026-12-02 160755" src="https://github.com/user-attachments/assets/260232ac-1cae-40b3-ad6a-9f3a3d87b010" />
<img width="960" height="564" alt="Screenshot 2026-12-02 160733" src="https://github.com/user-attachments/assets/efbd843e-1965-4f52-8197-159c82f6732b" />
<img width="960" height="564" alt="Screenshot 2026-12-02 160138" src="https://github.com/user-attachments/assets/7783012c-189b-434f-9790-ad1c9c763878" />
<img width="960" height="564" alt="Screenshot 2026-12-02 155839" src="https://github.com/user-attachments/assets/58be8eed-7103-4fe4-8244-9dbf24b1f168" />


## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
