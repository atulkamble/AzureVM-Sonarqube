Below is a simple **SonarQube basic project on Ubuntu** you can use as a hands-on lab.

### Architecture

```text
Developer
   |
   | git push
   v
GitHub Repository
   |
   | SonarScanner
   v
Ubuntu Server
   |
   +----------------------+
   | SonarQube Server     |
   | Port: 9000           |
   +----------------------+
             |
             v
      Code Quality Report
```

### 1. Project structure

```text
sonarqube-basic-project/
├── app.py
├── calculator.py
├── sonar-project.properties
└── README.md
```

Create it:

```bash
mkdir sonarqube-basic-project
cd sonarqube-basic-project

touch app.py
touch calculator.py
touch sonar-project.properties
```

### 2. Create Python code

`calculator.py`

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def divide(a, b):
    return a / b
```

`app.py`

```python
from calculator import add, subtract, divide

print("Addition:", add(10, 5))
print("Subtraction:", subtract(10, 5))
print("Division:", divide(10, 5))
```

Test:

```bash
python3 app.py
```

Expected:

```text
Addition: 15
Subtraction: 5
Division: 2.0
```

### 3. Configure SonarQube project

Create:

```bash
nano sonar-project.properties
```

Add:

```properties
sonar.projectKey=python-basic-project
sonar.projectName=Python Basic Project
sonar.projectVersion=1.0

sonar.sources=.
sonar.sourceEncoding=UTF-8
```

### 4. Verify SonarQube

If SonarQube is already installed:

```bash
sudo systemctl status sonarqube
```

Or:

```bash
ps aux | grep sonar
```

Check port:

```bash
sudo ss -lntp | grep 9000
```

SonarQube normally uses:

```text
http://<UBUNTU-PUBLIC-IP>:9000
```

Make sure the VM/cloud firewall or NSG allows:

```text
TCP 9000
```

### 5. Create project in SonarQube

Open the SonarQube UI and sign in.

For a fresh installation, the initial credentials are typically:

```text
username: admin
password: admin
```

Then:

```text
Create Project
    ↓
Local Project
    ↓
Project Name: Python Basic Project
Project Key: python-basic-project
    ↓
Set Up
    ↓
Generate Token
```

Save the generated token.

### 6. Install SonarScanner on Ubuntu

A convenient manual installation is:

```bash
cd /opt

sudo wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.2.0.5079-linux-x64.zip

sudo apt install unzip -y

sudo unzip sonar-scanner-cli-7.2.0.5079-linux-x64.zip

sudo mv sonar-scanner-7.2.0.5079-linux-x64 sonar-scanner
```

Add it to PATH:

```bash
echo 'export PATH=$PATH:/opt/sonar-scanner/bin' >> ~/.bashrc
source ~/.bashrc

sonar-scanner --version
```

For a real lab, check the current SonarScanner CLI version in the [official SonarScanner documentation](https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/scanners/sonarscanner/?utm_source=chatgpt.com) rather than assuming the example version above is still latest.

### 7. Run SonarQube analysis

Navigate to the project:

```bash
cd ~/sonarqube-basic-project
```

Run:

```bash
sonar-scanner \
  -Dsonar.projectKey=python-basic-project \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=<YOUR_TOKEN>
```

If SonarQube is running on another Ubuntu server:

```bash
sonar-scanner \
  -Dsonar.projectKey=python-basic-project \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://<SONARQUBE-IP>:9000 \
  -Dsonar.token=<YOUR_TOKEN>
```

You can also use the properties file and shorten the command:

```bash
sonar-scanner \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=<YOUR_TOKEN>
```

### 8. Check analysis results

Open:

```text
SonarQube
   ↓
Projects
   ↓
Python Basic Project
```

Review:

```text
Quality Gate
Bugs
Vulnerabilities
Security Hotspots
Code Smells
Duplications
Maintainability
Reliability
Security
```

### 9. Intentionally introduce a code-quality issue

Update `calculator.py`:

```python
def add(a, b):
    unused_variable = "not used"
    return a + b

def subtract(a, b):
    return a - b

def divide(a, b):
    return a / b
```

Run the scan again:

```bash
sonar-scanner \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=<YOUR_TOKEN>
```

Then refresh the SonarQube dashboard and examine the detected issues.

### Basic project workflow

```text
Python Code
    ↓
sonar-project.properties
    ↓
SonarScanner
    ↓
SonarQube Server :9000
    ↓
Static Code Analysis
    ↓
Quality Gate
    ↓
Pass / Fail
```

This is a good **first SonarQube lab** before moving to the production-style workflow:

```text
GitHub
   ↓
Azure DevOps Pipeline
   ↓
SonarQubePrepare
   ↓
Build / Test
   ↓
SonarQubeAnalyze
   ↓
SonarQubePublish
   ↓
Quality Gate
   ↓
Deployment
```

SonarSource provides the official [SonarQube documentation](https://docs.sonarsource.com/sonarqube-server/?utm_source=chatgpt.com) for server, scanner, and CI/CD configuration.
