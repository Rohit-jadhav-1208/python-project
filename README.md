
# Python Application Deployment using Jenkins

## Project Overview

This project demonstrates how to deploy a Python application on AWS EC2 using Jenkins, GitHub Webhook, and Gunicorn.

The application is accessible through the EC2 public IP address on port 5000.

## Technologies Used

- AWS EC2
- Amazon Linux 2023
- Python 3
- Jenkins
- GitHub Webhook
- Git
- Gunicorn
- Python Virtual Environment

## Architecture Flow

Developer
    ↓
GitHub Repository
    ↓
GitHub Webhook
    ↓
Jenkins
    ↓
Python Application
    ↓
AWS EC2 Instance
    ↓
Browser Output

## Project Structure

```text id="sgh32a"
python-project/
├── app.py
├── requirements.txt
├── README.md
└── screenshots/
    ├── input.png
    └── output.png
```

## Step-by-Step Implementation

### Step 1: Update System Packages

```bash id="qtw2s1"
sudo yum update -y
```

### Step 2: Install Python and Pip

```bash id="8m0ggk"
sudo yum install python3 python3-pip -y
```

Check the installed versions:

```bash id="3ctz5k"
python3 --version
pip --version
```

### Step 3: Install Git

```bash id="b9az7f"
sudo yum install git -y
```

### Step 4: Clone GitHub Repository

```bash id="rj77jv"
git clone https://github.com/Rohit-jadhav-1208/python-project.git
```

```bash id="5qmkz8"
cd python-project
```

### Step 5: Create Virtual Environment

```bash id="wq0pgc"
python3 -m venv myenv
```

Activate the virtual environment:

```bash id="2mt55l"
source myenv/bin/activate
```

### Step 6: Install Dependencies

```bash id="pr4z3c"
pip install -r requirements.txt
```

```bash id="8cr0xt"
pip install gunicorn
```

### Step 7: Configure Security Group

Allow Custom TCP port 5000 in the EC2 security group.

### Step 8: Run Python Application

```bash id="6rv0yq"
python3 app.py
```

### Step 9: Run Application in Background

```bash id="4fm1yz"
gunicorn --bind 0.0.0.0:5000 app:app --daemon
```

### Step 10: Configure Jenkins and GitHub Webhook

- Create a Jenkins job.
- Connect the GitHub repository.
- Configure deployment commands.
- Configure GitHub Webhook.
- Run the Jenkins build.

### Step 11: Access Application

```text id="ex43cb"
http://<EC2-PUBLIC-IP>:5000
```

## Project Screenshots

### 1. Input – Python Application Execution

<img width="950" height="508" alt="Screenshot 2026-12-26 121809" src="https://github.com/user-attachments/assets/f353a0a9-7064-44ec-ba0f-2b4ae3949c77" />


### 2. Output – Successful Application Deployment

<img width="960" height="540" alt="Screenshot 2026-12-26 121514" src="https://github.com/user-attachments/assets/5486d9b1-cfe8-4e2a-bd55-51d690837b87" />


## Learning Outcomes

- Python application deployment on AWS EC2.
- Jenkins automation.
- GitHub Webhook integration.
- Python virtual environment.
- Gunicorn background execution.
- EC2 security group configuration.
- Git and GitHub repository management.

## Author

Rohit Jadhav

Aspiring AWS Cloud and DevOps Engineer

## Training Institute

Fortune Cloud Technologies, Pune.
