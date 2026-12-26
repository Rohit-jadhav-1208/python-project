
# Python Application Deployment on AWS EC2

## Project Overview

This project demonstrates how to deploy a Python application on an AWS EC2 instance using Amazon Linux 2023, Python, and a virtual environment.

The application runs on port 5000 and is accessible through the EC2 public IP address.

## Technologies Used

- AWS EC2
- Amazon Linux 2023
- Python 3
- Python Pip
- Git
- GitHub
- Gunicorn
- Python Virtual Environment

## Project Architecture

```text id="8g1vbn"
GitHub Repository
        |
        v
AWS EC2 Instance
        |
        v
Python Virtual Environment
        |
        v
Python Application (Port 5000)
        |
        v
Browser Output
```

## Project Structure

```text id="owb3h1"
python-project/
├── app.py
├── requirements.txt
├── README.md
└── screenshots/
    ├── input.png
    └── output.png
```

## Step-by-Step Implementation

### Step 1: Launch AWS EC2 Instance

Launch an EC2 instance using Amazon Linux 2023.

### Step 2: Update System Packages

```bash id="wmgrgx"
sudo yum update -y
```

### Step 3: Install Python and Pip

```bash id="f6x5da"
sudo yum install python3 python3-pip -y
```

Check the Python and Pip versions:

```bash id="w2agqv"
python3 --version
pip --version
```

### Step 4: Install Git

```bash id="n6p54m"
sudo yum install git -y
```

### Step 5: Clone GitHub Repository

```bash id="3qrx6p"
git clone https://github.com/Rohit-jadhav-1208/python-project.git
```

Navigate to the project directory:

```bash id="m5xk28"
cd python-project
```

### Step 6: Create Virtual Environment

```bash id="l6xd5g"
python3 -m venv myenv
```

Activate the virtual environment:

```bash id="9ewxy5"
source myenv/bin/activate
```

### Step 7: Install Python Dependencies

```bash id="txx74g"
pip install -r requirements.txt
```

### Step 8: Configure EC2 Security Group

Allow the following inbound rules:

| Type | Protocol | Port |
|------|----------|------|
| SSH | TCP | 22 |
| Custom TCP | TCP | 5000 |

### Step 9: Run Python Application

```bash id="o8y22q"
python3 app.py
```

The application runs on port 5000.

### Step 10: Access Application in Browser

Open the following URL:

```text id="4xkzpg"
http://<EC2-PUBLIC-IP>:5000
```

## Project Screenshots

### 1. Input – Python Application Execution

<img width="950" height="508" alt="Screenshot 2026-12-26 121809" src="https://github.com/user-attachments/assets/29a96c3e-5a1c-4d5b-849b-6ac9acf644d8" />


### 2. Output – Successful Application Deployment

<img width="960" height="540" alt="Screenshot 2026-12-26 121514" src="https://github.com/user-attachments/assets/4a4a875c-e358-4ed1-b4ca-3c3ea2538d02" />


## Learning Outcomes

- Deploying a Python application on AWS EC2.
- Installing Python and Pip.
- Creating Python virtual environments.
- Installing application dependencies.
- Cloning GitHub repositories.
- Configuring EC2 security groups.
- Accessing applications using a public IP address and port number.

## Author

**Rohit Jadhav**

Aspiring AWS Cloud and DevOps Engineer

## Training Institute

Fortune Cloud Technologies, Pune.
