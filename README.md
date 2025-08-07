EC2 Apache Web Server on Custom VPC (AWS Project)

This project showcases the deployment of a static web application using an Apache HTTP Server hosted on an Amazon EC2 instance inside a custom Virtual Private Cloud (VPC).

The entire setup was configured manually via terminal and includes secure networking, server provisioning, and web content hosting.


---

🔧 Key Features:

✅ Custom VPC Setup: Created a fully isolated virtual network with public subnets and routing.

✅ Security Groups: Configured Inbound rules to allow HTTP (port 80) traffic.

✅ Apache Web Server: Installed and configured Apache to serve static HTML files.

✅ Index Page Hosted: Deployed a custom index.html file accessible via the EC2 Public IP.

✅ SSH Access: Connected securely to the EC2 instance using .pem key.

✅ Git Version Control: Used Git for local tracking and GitHub for remote hosting.



---

📁 Folder Structure:

ec2-apache-webserver/
│
├── index.html          # Custom homepage served by Apache
├── README.md           # Project overview and instructions


---

🖥 Live Demo:

After successful setup, the website is accessible via:

http://<your-ec2-public-ip>


---

🛠 Tech Stack:

Amazon EC2

Amazon VPC (Custom)

Apache HTTP Server

Git & GitHub

Linux (Amazon Linux 2)

SSH + Key Pair Authentication



---

💡 Learning Outcome:

Hands-on understanding of provisioning EC2 instances inside a secure, custom VPC, configuring Apache server, handling Linux CLI, and managing project deployment on GitHub.
L
