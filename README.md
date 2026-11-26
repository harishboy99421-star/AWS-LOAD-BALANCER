## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

<img width="1920" height="1020" alt="Screenshot 2026-11-02 194332" src="https://github.com/user-attachments/assets/57ee7c5c-de61-4d98-9d6b-ac9c13a73474" />
<img width="1920" height="1020" alt="Screenshot 2026-11-25 213749" src="https://github.com/user-attachments/assets/334e5e42-d14d-44a9-8ca8-b65fd802320f" />
<img width="1920" height="1020" alt="Screenshot 2026-11-25 213802" src="https://github.com/user-attachments/assets/6950deb3-c432-489d-91c3-f8f59e9fa4aa" />
<img width="1920" height="1020" alt="Screenshot 2026-11-25 214431" src="https://github.com/user-attachments/assets/31df00e3-f212-4661-b5ad-9ec1701086db" />
<img width="1862" height="982" alt="Screenshot 2026-11-25 214803" src="https://github.com/user-attachments/assets/a89fbdf8-587f-4d77-8aa4-550d6fc7b5dd" />
<img width="1888" height="1012" alt="Screenshot 2026-11-25 215705" src="https://github.com/user-attachments/assets/3e595861-8ecf-4d53-8fd8-d83237819bc2" />
<img width="1890" height="973" alt="Screenshot 2026-11-25 220316" src="https://github.com/user-attachments/assets/f97c80bc-9dfc-4c3e-a14f-ed7b0a3fedba" />
<img width="1887" height="1032" alt="Screenshot 2026-11-25 230349" src="https://github.com/user-attachments/assets/8910fb9f-114e-4adc-aa6f-cd97d33fa762" />
<img width="1865" height="951" alt="Screenshot 2026-11-25 230801" src="https://github.com/user-attachments/assets/c5e78019-27df-48ce-90be-f767e76f5ad7" />
<img width="1911" height="960" alt="Screenshot 2026-11-25 231024" src="https://github.com/user-attachments/assets/2f9c04fc-13bd-4e2c-ae56-d61d639e024f" />
