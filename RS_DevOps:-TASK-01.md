
# Task 1:
 
aws --version 

![image](https://github.com/user-attachments/assets/47874f9e-e813-4290-8ef5-41cb17f6d471)

 

terraform -v
 
![image](https://github.com/user-attachments/assets/138fcf37-8cbc-451a-8f90-f7ed18a126fd)

 
User-creation

![image](https://github.com/user-attachments/assets/047dc8d2-3bd5-4f27-b6a5-6a0c883f0ea3)

 
User-permission
 
 
 
![image](https://github.com/user-attachments/assets/c041cc8f-9e73-44ea-9195-3e6f36e0642c)

 
![image](https://github.com/user-attachments/assets/27192f14-725c-45b8-8c79-caf02c903ea5)

 
![image](https://github.com/user-attachments/assets/eee2f76d-80bc-4495-8b9e-4ce68250247c)

 
Enable MFA
 
 
![image](https://github.com/user-attachments/assets/63abc66b-27fe-4b31-abda-b740310012ad)

 
 
![image](https://github.com/user-attachments/assets/fbb68b3d-e4e3-4398-846f-3d5aee66cdc1)

 
![image](https://github.com/user-attachments/assets/b98eaa18-b997-42a3-8049-a07a77e675b2)

![image](https://github.com/user-attachments/assets/ab0b14a2-f280-4856-9886-d2ef906e4100)
 
 
 
Configured new user using aws configure command
 
**aws ec2 describe-instance-types --instance-types t4g.nano**
 
 
![image](https://github.com/user-attachments/assets/a07d219c-109c-4011-bd8f-c5a814b3ee64)

 
 
Created Repo : RS_DevOps
 
 
![image](https://github.com/user-attachments/assets/e410914e-f673-4ef3-a0cb-2e3c32400e45)

 
 Created S3 bucket

![image](https://github.com/user-attachments/assets/7ae2125e-ca22-4b3d-af29-389466c69838)
 
 
 
Created IAM role  GithubActionsRole and provided all the access mentioned below:
 
•	AmazonEC2FullAccess
•	AmazonRoute53FullAccess
•	AmazonS3FullAccess
•	IAMFullAccess
•	AmazonVPCFullAccess
•	AmazonSQSFullAccess
•	AmazonEventBridgeFullAccess
 
 
Configured IDP and Trust polices under IAM
 
 
![image](https://github.com/user-attachments/assets/074ba888-b795-4e43-a701-68fab0fafccd)

 
![image](https://github.com/user-attachments/assets/45d7cfa3-f81c-4519-aa1c-a3a7efac5a36)


 
 
 
Created Workflow under .github/workflow to run create infrastructure with terraform
 
You can see results here:
https://github.com/pratikn2024/RS_DevOPS/actions
![image](https://github.com/user-attachments/assets/1efa98f5-c1a9-4b5d-a500-53999c4f9fa5)
****
 
 
 
 
 


