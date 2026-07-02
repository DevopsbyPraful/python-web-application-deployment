# Python Application Deployment on AWS EC2

## Project Overview

This project demonstrates the deployment of a Python web application on an AWS EC2 instance using Python, Pip, Git, Virtual Environment, and Gunicorn.

The application source code was cloned from GitHub, dependencies were installed, and the application was successfully deployed on Amazon Linux.

Through this project, I gained hands-on experience with Python application deployment, package management, Linux administration, and cloud hosting.

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| AWS EC2 | Cloud Virtual Server |
| Amazon Linux  | Operating System |
| Python 3 | Application Runtime |
| Pip | Package Management |
| Git | Source Code Management |
| Gunicorn | Python WSGI Server |
| GitHub | Source Code Repository |

---




## Project Architecture

![Python Application Architecture](screenshots/architecture.png)

---

## Project Objectives

- Install Python and Pip
- Install Git
- Clone source code from GitHub
- Create Python virtual environment
- Install project dependencies
- Run Python application
- Configure Security Group
- Access application through browser
- Deploy application using Gunicorn

---

# Implementation Steps

## Step 1: Launch AWS EC2 Instance

- Login to AWS Console
- Launch Amazon Linux 2023 EC2 Instance
- Configure Security Group
- Enable SSH (Port 22)
- Download PEM Key Pair

The EC2 instance was launched successfully and is in the running state.


![EC2 Instance](screenshots/instance.png)

---

## Step 2: Connect to AWS EC2 Server

```bash
ssh -i project.pem ec2-user@YOUR_PUBLIC_IP
```

Successfully connected to the Linux server using SSH.


![SSH Login](screenshots/ssh-login.png)

---

## Step 3: Install Python and Pip

```bash
sudo yum install python3 -y

sudo yum install python3-pip -y
```

Installed Python and Pip successfully.


![Package Installation](screenshots/p-installation.png)

---

## Step 4: Install Git and Clone Repository

```bash
sudo yum install git -y

sudo git clone https://github.com/iamtruptimane/pythonapp.git
```

Installed Git and cloned the Python application repository from GitHub successfully.


![Git Clone](screenshots/git-clone.png)

---

## Step 5: Create and Activate Python Virtual Environment

```bash
cd pythonapp

sudo python3 -m venv myenv

source myenv/bin/activate
```

Created a Python virtual environment and activated it successfully.


![Virtual Environment](screenshots/environment.png)

---

## Step 6: Install Application Dependencies and Run Application

```bash
sudo pip install -r requirements.txt

sudo python3 app.py
```

Installed all required Python packages and started the application successfully.


![Application Running](screenshots/app-running.png)

---

## Step 7: Configure Security Group for Port 5000

To access the Python application from a browser, inbound traffic on port **5000** was allowed in the EC2 Security Group.

| Type | Protocol | Port Range | Source |
|--------|----------|------------|---------|
| Custom TCP | TCP | 5000 | 0.0.0.0/0 |

Successfully configured the Security Group to allow application traffic on port 5000.


![Security Group Port 5000](screenshots/sg-group.png)

---

## Step 8: Access Application in Browser

Open the application using the EC2 Public IP and port 5000.

```text
http://PUBLIC_IP:5000
```

Verified that the application is accessible through the web browser.


![Application Output](screenshots/final-output.png)

---

## Step 9: Deploy Application Using Gunicorn

```bash
sudo gunicorn --bind 0.0.0.0:5000 app:app --daemon
```

Deployed the Python application using Gunicorn and started it as a background process.


![Gunicorn Deployment](screenshots/gunicorn.png)

---

## Project Output

- Successfully installed Python and Pip
- Installed Git and cloned source code from GitHub
- Created Python virtual environment
- Installed project dependencies
- Executed Python application
- Configured Security Group for port 5000
- Accessed application through browser
- Deployed application using Gunicorn

---

## Learning Outcomes

- Python Application Deployment
- AWS EC2 Management
- Linux Administration
- Git and GitHub Operations
- Virtual Environment Management
- Package Management using Pip
- Security Group Configuration
- Gunicorn Configuration
- Linux Process Management

---

## Author

Praful Patil

---

## Conclusion

This project provided practical experience in deploying a Python web application on AWS EC2 using Python, Git, Pip, Virtual Environment, and Gunicorn. It helped me understand application deployment, dependency management, Linux administration, and cloud-based hosting.