# AWS EC2 Web Application Deployment

Deploy a sample web application on an AWS EC2 instance using the Apache2 web server.

## Overview
This project covers launching an EC2 instance, configuring security groups, connecting via SSH, installing Apache2, and deploying a custom HTML page.

---

### Task 1: Launch EC2 Instance
1. Log in to the AWS Console.
2. Launch a **t2.micro** instance with **Ubuntu 24.04/22.04 LTS**.
3. Create/select a key pair (`.pem`) for SSH.

![EC2 Instance Running](pics/Screenshot_20260204_171225.png)

---

### Task 2: Configure Security Groups
Add inbound rules to allow traffic:
- **SSH (Port 22)**: From your IP.
- **HTTP (Port 80)**: From anywhere (`0.0.0.0/0`).

![Security Group Rules](pics/Screenshot_20260204_171331.png)

---

### Task 3: Connect via SSH
Connect using your terminal:
```bash
ssh -i "your-key.pem" ubuntu@<public-ip>
```

![SSH Login Success](pics/Screenshot_20260204_171433.png)

---

### Task 4: Install Apache2
Run the following commands:
```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
```

![Installing Apache](pics/Screenshot_20260204_171524.png)
![Apache Status](pics/Screenshot_20260204_171726.png)

---

### Task 5: Test Web Access
Open your browser and enter the EC2 **Public IP Address**. You should see the default Apache2 page or your custom store.

![Apache Default/LiteShop Page](pics/Screenshot_20260204_172347.png)

---

### Task 6: Deploy Custom Web App
1. Navigate to `/var/www/html`.
2. Create/edit `index.html`:
```bash
cd /var/www/html
sudo nano index.html
```
3. Add your HTML content and save.

![Deploying index.html](pics/Screenshot_20260204_172332.png)
![Custom Web App](pics/Screenshot_20260204_171539.png)

---

## 
