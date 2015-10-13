1. Read https://aws.amazon.com/free/ carefully! E.g., t2.**micro** instance 

2. Create EC2 instance

3. Check **Billing & Cost Management** to make sure there is no additional cost

4. Connect instance
Your key must not be publicly viewable for SSH to work. Use this command if needed:
chmod 400 xxx.pem

Connect to your instance using its Public IP
Example:
ssh -i "xxx.pem" ubuntu@xx.xx.xx.xx

5. If you want to login without xxx.pem: 
First login with xxx.pem (see Step 4) then do as follow:
(a) $ sudo adduser yourname [Enter]
(b) Edit /etc/ssh/sshd_config setting

`` PasswordAuthentication yes ``
(c) Restart the sshd with
$ sudo service sshd restart
or 
In Ubuntu, install sshd client and server with these commands:
``` bash
sudo apt-get install openssh-client
sudo apt-get install openssh-server
```
Then, to restart sshd, type:
`` sudo /etc/init.d/ssh restart ``