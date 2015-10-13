1. Read https://aws.amazon.com/free/ carefully! E.g., t2.**micro** instance 

2. Create EC2 instance

3. Check **Billing & Cost Management** to make sure there is no additional cost

4. Connect instance
Your key must not be publicly viewable for SSH to work. Use this command if needed:
chmod 400 xxx.pem

Connect to your instance using its Public IP
Example:
ssh -i "xxx.pem" ubuntu@xx.xx.xx.xx

5.If you want to login without xxx.pem:  <br>
First login with xxx.pem (see Step 4) then do as follow: <br>
(a) $ sudo adduser yourname [Enter] <br>
(b) Edit /etc/ssh/sshd_config setting <br>

`` PasswordAuthentication yes ``<br>
(c) Restart the sshd with<br>
`` $ sudo service sshd restart `` <br>
or <br>
In Ubuntu, install sshd client and server with these commands: <br>
``` bash
sudo apt-get install openssh-client
sudo apt-get install openssh-server
```

6. change the user to sudoer <br>
> username is not in the sudoers file. This incident will be reported. <br>
`` sudo usermod -aG sudo,adm yourname `` <br>

7. Then, to restart sshd, type: <br>
`` sudo /etc/init.d/ssh restart `` <br>