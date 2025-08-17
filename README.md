Linux VM Web Server Setup 🚀
This project demonstrates how to create a Linux VM, configure a web server (NGINX), and make it publicly accessible.

📌 Prerequisites
AWS account (or any cloud provider)

Basic knowledge of Linux commands

Git & GitHub

1️⃣ Create Linux VM
Log in to AWS Management Console.

Launch a new EC2 instance:

AMI: Ubuntu 22.04 LTS

Instance type: t2.micro (Free tier)

Key pair: Create or use existing

Security Group: Allow SSH (22)

Connect to VM:
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
2️⃣ Update Packages
sudo apt update && sudo apt upgrade -y
3️⃣ Install NGINX
sudo apt install nginx -y
Check status:
sudo systemctl status nginx
4️⃣ Configure Firewall / Security Group
Go to AWS EC2 → Security Groups.

Edit inbound rules → Add:

Type: HTTP

Port: 80

Source: 0.0.0.0/0

Save.

Restart NGINX:

sudo systemctl restart nginx
5️⃣ Verify
Open in browser: http://<EC2_PUBLIC_IP>

You should see the NGINX Welcome Page 🎉 like this

<img width="1087" height="446" alt="image" src="https://github.com/user-attachments/assets/67a48908-8065-4311-b071-52bb4b0d0e2f" />


