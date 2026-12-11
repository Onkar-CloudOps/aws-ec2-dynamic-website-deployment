<div align="center">

![Banner](https://capsule-render.vercel.app/api?type=waving&color=0:FF9900,50:E83E8C,100:4B2DBD&height=220&section=header&text=AWS%20EC2%20Website%20Deployment&fontSize=40&fontColor=ffffff&animation=fadeIn)

### 🚀 Host. Deploy. Access. From Anywhere! 🌍

![Amazon EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge) ![Amazon Linux](https://img.shields.io/badge/Amazon_Linux-232F3E?style=for-the-badge&logo=linux&logoColor=white) ![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-B8960C?style=for-the-badge&logo=javascript&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

[✨ Tech Stack](#-tech-stack) • [🏗️ Architecture](#️-architecture) • [⚙️ Deployment](#️-deployment-steps) • [🛠️ Troubleshooting](#️-troubleshooting)

</div>

---

> A frontend website hosted on **Amazon EC2** with **Apache HTTPD**, version-controlled using **Git & GitHub**.

<div align="center">
<img width="850" alt="Live website served from EC2" src="https://github.com/user-attachments/assets/6a3b081d-6b4a-4036-a8d0-40e90e22a794" />
</div>

## ✨ Tech Stack

| Area | Technology |
|---|---|
| Cloud | Amazon EC2 |
| Operating system | Amazon Linux |
| Web server | Apache HTTPD |
| Frontend | HTML, CSS, JavaScript |
| File transfer | WinSCP (SFTP) |
| Version control | Git, GitHub |

## 🏗️ Architecture

```mermaid
flowchart LR
    A["💻 Local machine<br>Windows"] -->|WinSCP| B["📁 EC2<br>/home/ec2-user"]
    B -->|sudo mv| C["🪶 Apache<br>/var/www/html"]
    C -->|HTTP 80| D["🌐 Browser"]
    C -->|git push| E["🐙 GitHub"]
    style A fill:#1572B6,color:#fff
    style B fill:#FF9900,color:#000
    style C fill:#D22128,color:#fff
    style D fill:#1A7F37,color:#fff
    style E fill:#6F42C1,color:#fff
```

## ⚙️ Deployment Steps

### 🖥️ 1. Launch the EC2 instance

| Setting | Value |
|---|---|
| Instance name | WebServer |
| Instance type | t3.micro |
| Region | us-east-2 (Ohio) |
| Operating system | Amazon Linux |

**Security Group inbound rules**

| Type | Port | Source | Purpose |
|---|---|---|---|
| HTTP | 80 | 0.0.0.0/0 | Public website traffic |
| SSH | 22 | Your public IP only | Administration and file transfer |

<div align="center">
<img width="850" alt="EC2 console showing the WebServer instance" src="https://github.com/user-attachments/assets/b8ec7f63-dcd5-4988-8e24-406121092d38" />
</div>

### 🔑 2. Connect to the instance

```bash
ssh -i /path/to/key.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

### 🪶 3. Install and start Apache

```bash
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

### 📤 4. Upload the website files

In WinSCP, connect using SFTP with your instance's public IP, username `ec2-user` and your key file. Upload the website files to `/home/ec2-user/`.

<div align="center">
<img width="750" alt="WinSCP upload to /home/ec2-user" src="https://github.com/user-attachments/assets/355e0b9f-6729-4a0a-b1a5-c9d8ccaad591" />
</div>

### 📂 5. Move the files to the web root

```bash
sudo mv /home/ec2-user/* /var/www/html/
sudo chown -R ec2-user:ec2-user /var/www/html
ls /var/www/html
```

### 🌐 6. Open the website

Visit `http://YOUR_EC2_PUBLIC_IP`. You should see the page shown at the top of this README.

> [!TIP]
> The public IP may change after a stop and start unless an Elastic IP is attached.

### 🐙 7. Push the code to GitHub

```bash
sudo yum install git -y
cd /var/www/html
git init
git status
```

<div align="center">
<img width="700" alt="git status before the first commit" src="https://github.com/user-attachments/assets/094bd1a4-0aca-4f6e-a94d-feb351277fc2" />
</div>

```bash
git add -A
git commit -m "HTML website code"
git remote add origin https://github.com/Onkar-CloudOps/aws-ec2-dynamic-website-deployment.git
git branch -M main
git push -u origin main
```

> [!WARNING]
> GitHub asks for a Personal Access Token instead of your password. Never commit keys, tokens or `.pem` files.

### 🔒 8. Block public access to `.git`

> [!IMPORTANT]
> The repository is inside the web root, so stop Apache from serving the Git data.

```bash
echo '<DirectoryMatch "/\.git">
    Require all denied
</DirectoryMatch>' | sudo tee /etc/httpd/conf.d/block-git.conf
sudo systemctl restart httpd
```

<details>
<summary><b>⌨️ View the command history from the server</b></summary>
<br>
<div align="center">
<img width="800" alt="Linux command history" src="https://github.com/user-attachments/assets/09fa8a1c-8803-454f-bf22-0892a73a5168" />
</div>
</details>

## 🛠️ Troubleshooting

If the page does not load, check that:

- Apache is running (`sudo systemctl status httpd`)
- You are using the instance's current public IP
- The Security Group allows inbound HTTP on port 80
- The URL starts with `http://`, not `https://`
- `index.html` is in `/var/www/html`

## 🎯 Skills Demonstrated

- Launching and accessing an EC2 instance
- Linux file and service management
- Deploying a website with Apache
- Configuring Security Groups
- Using Git and GitHub

## 🔮 Future Improvements

- Automate deployment with a Bash script
- Add HTTPS, an Elastic IP and a custom domain
- Build a CI/CD pipeline with GitHub Actions
- Add Auto Scaling and a Load Balancer
- Monitor with CloudWatch
- Add a server-side backend (PHP or Node.js)

## 🎨 Credits

Website template: [Dimension](https://html5up.net/dimension) by [HTML5 UP](https://html5up.net), free under the Creative Commons Attribution 3.0 license.

---

<div align="center">

### 💡 Learn. Build. Grow! 🌱

⭐ **If you like this project, give it a star!** ⭐

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:4B2DBD,50:E83E8C,100:FF9900&height=120&section=footer)

</div>
