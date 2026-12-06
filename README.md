## 🧠 What is SonarQube? (Theory – Must Remember)

**SonarQube** is a **Static Code Analysis** tool used to:

* Detect **bugs**
* Identify **security vulnerabilities**
* Measure **code smells**
* Enforce **code quality gates**
* Track **technical debt**

Built by **SonarSource**, SonarQube works with:

* Java, Python, JavaScript, C#, Go, etc.
* CI/CD tools: Jenkins, GitHub Actions, Azure DevOps

---

### Components

| Component                 | Purpose             |
| ------------------------- | ------------------- |
| **Web Server**            | UI & API            |
| **Compute Engine**        | Background analysis |
| **Database (PostgreSQL)** | Stores results      |
| **Sonar Scanner**         | Scans source code   |

---

## ☁️ Azure VM Requirements (Ubuntu)

| Item    | Value                               |
| ------- | ----------------------------------- |
| OS      | Ubuntu 20.04 / 22.04                |
| VM Size | **Standard_B2s or higher**          |
| RAM     | **Minimum 2 GB (4 GB recommended)** |
| Java    | **OpenJDK 17 (Mandatory)**          |
| Ports   | `9000` (SonarQube UI)               |

👉 **Azure NSG**: Allow **Inbound TCP 9000**

---

## 🔧 Step-by-Step Installation on Azure VM (Ubuntu)

### 1️⃣ Update System

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install zip tree -y
```
### 2️⃣ Install Java 17 (Mandatory)

```bash
sudo apt install -y openjdk-25-jdk wget unzip
java -version
javac -version
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

✔️ SonarQube **will NOT start** with Java 8 or 11

## Sonar Scanner on Ubuntu
# sonar scanner installation & configuration 
```
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.1.0.6389.zip
sudo unzip sonar-scanner-cli-8.1.0.6389.zip
sudo mv sonar-scanner-8.1.0.6389/ sonar-scanner
echo 'export PATH=$PATH:/opt/sonar-scanner/bin' | sudo tee /etc/profile.d/sonar-scanner.sh 
source /etc/profile.d/sonar-scanner.sh
sonar-scanner -h
sonar-scanner -v
```

---

### 3️⃣ Kernel & System Limits (VERY IMPORTANT)

```bash
sudo nano /etc/sysctl.conf
```

Add:

```ini
vm.max_map_count=262144
fs.file-max=65536
```

Apply:

```bash
sudo sysctl -p
```

User limits:

```bash
sudo nano /etc/security/limits.conf
```

Add:

```ini
sonarqube   -   nofile   65536
sonarqube   -   nproc    4096
```

---

### 4️⃣ Create SonarQube User

```bash
sudo useradd sonarqube
sudo passwd sonarqube
```

---

### 5️⃣ Install PostgreSQL (Recommended DB)

```bash
sudo apt install postgresql postgresql-contrib -y
sudo systemctl start postgresql
```

```bash
sudo -i -u postgres
psql
```

```sql
CREATE DATABASE sonarqube;
CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonar@123';
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
ALTER DATABASE sonarqube OWNER TO sonar;
ALTER SCHEMA public OWNER TO sonar;
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
GRANT ALL ON SCHEMA public TO sonar;
\q
exit
```

---

### 6️⃣ Download & Setup SonarQube

```bash
cd /opt
version=26.12.0.136340
zip="sonarqube-${version}.zip"

sudo curl -fL -o "$zip" "https://binaries.sonarsource.com/Distribution/sonarqube/$zip" &&
  sudo unzip -tq "$zip" &&
  sudo unzip -q "$zip" &&
  sudo mv -T "sonarqube-${version}" sonarqube &&
  (id sonarqube >/dev/null 2>&1 || sudo useradd --system --user-group sonarqube) &&
  sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

```bash
sudo wget -O sonarqube-9.9.3.79811.zip \
  https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.3.79811.zip &&
  sudo unzip -q sonarqube-9.9.3.79811.zip &&
  sudo mv -T sonarqube-9.9.3.79811 sonarqube &&
  sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.3.79811.zip
sudo unzip sonarqube-9.9.3.79811.zip
sudo mv sonarqube-9.9.3.79811 sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

---

### 7️⃣ Configure Database

```bash
sudo nano /opt/sonarqube/conf/sonar.properties
```

```ini
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar@123
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube
```

---

### 8️⃣ Create Systemd Service

```bash
sudo nano /etc/systemd/system/sonarqube.service
```

```ini
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=sonarqube
Group=sonarqube
Restart=always
LimitNOFILE=65536
LimitNPROC=4096

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
sudo systemctl status sonarqube
```

```
sudo ss -lntp | grep 9000
```
OR
```
curl -I http://localhost:9000
```
---

### 9️⃣ Access UI

```
http://<Azure_VM_Public_IP>:9000
```

| Default Login     |
| ----------------- |
| **admin / admin** |

⚠️ You will be forced to change password

---

## 🔍 Sonar Scanner Installation (For Code Analysis)

```bash
sudo apt install unzip -y
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.0.1.3006-linux.zip
sudo unzip sonar-scanner-cli-*.zip
sudo mv sonar-scanner-* sonar-scanner
```

```bash
sudo nano /etc/profile.d/sonar.sh
```

```bash
export PATH=$PATH:/opt/sonar-scanner/bin
```

```bash
source /etc/profile.d/sonar.sh
sonar-scanner --version
```

---

## 🧪 Practice: Scan a Sample Project

### 1️⃣ Generate Token

* SonarQube UI → **My Account → Security → Generate Token**

---

### 2️⃣ Sample Project

```bash
mkdir sonar-demo
cd sonar-demo
nano app.py
```

```python
print("Hello SonarQube")
```

---

### 3️⃣ sonar-project.properties

```bash
nano sonar-project.properties
```

```ini
sonar.projectKey=python-demo
sonar.projectName=Python Demo
sonar.projectVersion=1.0
sonar.sources=.
sonar.language=py
sonar.sourceEncoding=UTF-8
sonar.host.url=http://localhost:9000
sonar.login=<TOKEN>
```

---

### 4️⃣ Run Scan

```bash
sonar-scanner
```

✔️ Results appear on Dashboard

---

## 🚦 Quality Gates (Interview Favorite)

| Metric          | Meaning         |
| --------------- | --------------- |
| Bugs            | Runtime errors  |
| Vulnerabilities | Security issues |
| Code Smells     | Maintainability |
| Coverage        | Test coverage   |
| Duplications    | Repeated code   |

❌ **Fail Build if Quality Gate Fails** (CI/CD)

---

## 🔐 Security Best Practices

* Use **PostgreSQL**, not H2 (prod)
* Store tokens in **Azure Key Vault**
* Restrict port `9000` to trusted IPs
* Enable **LDAP / SSO** if required

---

## 🧠 Common Errors & Fixes

| Error                      | Fix                      |
| -------------------------- | ------------------------ |
| `vm.max_map_count too low` | Update sysctl            |
| Java version error         | Install Java 17          |
| Port 9000 not accessible   | NSG rule                 |
| DB connection failed       | Check `sonar.properties` |

---

## 🎯 Interview One-Liners

* SonarQube is **static**, not dynamic analysis
* Java 17 is **mandatory**
* Scanner runs **outside** SonarQube server
* Quality Gates stop bad code in CI/CD
* PostgreSQL is **recommended for prod**

---

**SonarQube + Jenkins setup on Azure VM (Ubuntu)** that you can **teach, demo, and use in real CI/CD** 🚀
---

## 🧩 What We Are Building (Flow)

```
Developer → Git Commit
        ↓
     Jenkins
        ↓
  SonarQube Scan
        ↓
  Quality Gate
   ✔ / ❌
        ↓
 Build / Stop
```

---

## 🧠 Tools Involved

* **Jenkins** → CI/CD Orchestrator
* **SonarQube** → Code Quality & Security

---

## ☁️ Azure VM Setup (Quick Checklist)

| Item         | Value                            |
| ------------ | -------------------------------- |
| OS           | Ubuntu 20.04 / 22.04             |
| VM Size      | **Standard_B2s / B4ms**          |
| Ports        | 8080 (Jenkins), 9000 (SonarQube) |
| Java         | OpenJDK 17                       |
| Jenkins User | jenkins                          |

> ✅ Jenkins & SonarQube can run on **same VM** for labs
> ❌ For production → **separate VMs**

---

# 🔹 PART 1: Jenkins Installation on Azure VM

### 1️⃣ Install Java 17

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version
```

---

### 2️⃣ Install Jenkins

```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
/usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y
```

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins
```

### 3️⃣ Access Jenkins

```
http://<Azure_VM_Public_IP>:8080
```

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

## 🔹 PART 2: SonarQube Prerequisite (Assumed Installed)

✔️ SonarQube running at:

```
http://<Azure_VM_Public_IP>:9000
```

✔️ Token created:

```
SonarQube → My Account → Security → Generate Token
```

---

## 🔹 PART 3: Jenkins ↔ SonarQube Integration

### 1️⃣ Install Required Jenkins Plugins

**Manage Jenkins → Plugins → Install**

* ✅ SonarQube Scanner
* ✅ Pipeline
* ✅ Git

Restart Jenkins 🔄

---

### 2️⃣ Configure SonarQube Server in Jenkins

**Manage Jenkins → System → SonarQube servers**

| Field      | Value                   |
| ---------- | ----------------------- |
| Name       | SonarQube               |
| Server URL | `http://localhost:9000` |
| Token      | SonarQube Token         |

✔️ Check **“Environment variables”**

---

### 3️⃣ Configure Sonar Scanner Tool

**Manage Jenkins → Tools → SonarQube Scanner**

| Field                 | Value        |
| --------------------- | ------------ |
| Name                  | SonarScanner |
| Install Automatically | ✅            |

---

## 🔹 PART 4: Jenkins User Permissions (CRITICAL)

```bash
sudo usermod -aG sudo jenkins
sudo usermod -aG sonarqube jenkins
sudo systemctl restart jenkins
```

---

## 🔹 PART 5: Sample Git Project (Python)

```bash
mkdir sonar-python-demo
cd sonar-python-demo
```

```python
# app.py
def add(a,b):
    return a+b
```

```ini
# sonar-project.properties
sonar.projectKey=python-jenkins
sonar.projectName=Python Jenkins Sonar
sonar.sources=.
sonar.language=py
sonar.sourceEncoding=UTF-8
```

Push this to GitHub repo ✅

---

## 🔹 PART 6: Jenkins Freestyle Job (Beginner-Friendly)

### Job → **Freestyle Project**

**Source Code Management**

* Git Repo URL

**Build Steps → Execute SonarQube Scanner**

```
SonarScanner
```

Save → Build Now 🚀

✔️ Result visible in SonarQube Dashboard

---

## 🔹 PART 7: Jenkins Pipeline (REAL-WORLD)

### Jenkinsfile

```groovy
pipeline {
    agent any

    tools {
        sonarScanner 'SonarScanner'
    }

    environment {
        SONAR_HOST_URL = 'http://localhost:9000'
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/your-repo/sonar-python-demo.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                    sonar-scanner \
                    -Dsonar.projectKey=python-jenkins \
                    -Dsonar.sources=. \
                    -Dsonar.host.url=$SONAR_HOST_URL
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 1, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
```

✔️ Pipeline **fails automatically** if Quality Gate ❌

---

## 🚦 Quality Gate Explained (Interview GOLD)

| Gate                | Purpose         |
| ------------------- | --------------- |
| Bugs = 0            | Stability       |
| Vulnerabilities = 0 | Security        |
| Code Smells         | Maintainability |
| Coverage ≥ 80%      | Test quality    |

💡 **waitForQualityGate** = Production blocker

---

## 🔐 Best Practices (Production)

* Store Sonar token in **Jenkins Credentials**
* Separate SonarQube & Jenkins VMs
* Restrict ports via **Azure NSG**
* PostgreSQL DB for SonarQube
* Use Webhooks for fast Quality Gate response

---

## ❌ Common Errors & Fixes

| Issue                     | Fix                 |
| ------------------------- | ------------------- |
| `sonar-scanner not found` | Configure Tools     |
| Quality gate stuck        | Add webhook         |
| Permission denied         | Jenkins user access |
| Port blocked              | Azure NSG rule      |

---

## 🎯 Interview One-Liners

* SonarQube performs **static analysis**
* Jenkins enforces **quality gates**
* Pipeline fails before deployment
* Scanner runs **on Jenkins node**
* Tokens replace passwords

---


