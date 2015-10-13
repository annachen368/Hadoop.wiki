1. Read https://aws.amazon.com/free/ carefully! E.g., t2.**micro** instance 

2. Create EC2 instance

3. Check **Billing & Cost Management** to make sure there is no additional cost

4. Connect instance
Your key must not be publicly viewable for SSH to work. Use this command if needed:
chmod 400 xxx.pem

Connect to your instance using its Public IP
Example:
ssh -i "xxx.pem" ubuntu@xx.xx.xx.xx

