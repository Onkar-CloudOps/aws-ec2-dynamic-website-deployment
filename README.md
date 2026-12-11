# Static Website Deployment on AWS EC2

A static HTML website hosted on an Amazon EC2 instance with the Apache web server (`httpd`), with the source code version-controlled using Git and GitHub.

## Tech Stack

| Component | Used |
|---|---|
| Cloud | AWS EC2 (`t3.micro`, `us-east-2`) |
| Web server | Apache HTTP Server |
| File transfer | WinSCP (SFTP) |
| Remote access | PuTTY (SSH) |
| Version control | Git, GitHub |

## Architecture

```
Local PC ──WinSCP──> EC2 (/home/ec2-user) ──mv──> /var/www/html ──HTTP──> Browser
                                                       │
                                                       └──git push──> GitHub
```

## Deployment Steps

### 1. Launch an EC2 instance

Launch an instance named `WebServer`. In its security group, allow SSH (port 22) from your IP and HTTP (port 80) from anywhere.

![EC2 instance running](screenshots/02-ec2-instance.png)

### 2. Upload the website files

Connect with WinSCP as `ec2-user` and upload the files to `/home/ec2-user/`.

![Uploading files with WinSCP](screenshots/01-winscp-upload.png)

### 3. Install and start Apache

```bash
sudo -i
yum install httpd -y
systemctl start httpd
systemctl enable httpd
```

### 4. Move the files to the web root

```bash
mv /home/ec2-user/* /var/www/html/
cd /var/www/html
```

### 5. Open the website

Visit `http://<EC2-Public-IP>` in a browser.

![Live website](screenshots/05-live-website.png)

### 6. Initialize Git

```bash
yum install git -y
git init
git status
```

![Git status before the first commit](screenshots/04-git-status.png)

### 7. Commit and push to GitHub

```bash
git add .
git commit -m "HTML website code"
git remote add origin https://github.com/Onkar-CloudOps/aws-ec2-dynamic-website-deployment.git
git branch -M main
git push -u origin main
```

GitHub asks for a personal access token in place of your account password.

## Command History

![Commands run on the server](screenshots/03-command-history.png)

## Credits

Website template: [Dimension](https://html5up.net/dimension) by [HTML5 UP](https://html5up.net), released under the Creative Commons Attribution 3.0 license.

## Author

[Onkar-CloudOps](https://github.com/Onkar-CloudOps)
