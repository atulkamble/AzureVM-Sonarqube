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

## 🏗️ SonarQube Architecture (High-Level)

![Image](https://scm.thm.de/sonar/images/embed-doc/images/architecture-integrate.png)

![Image](https://blogs.perficient.com/files/Components-of-SonarQube-640x312.png)

![Image](https://www.mytechramblings.com/img/sonarqube-dev-cycle.png)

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
```

---

### 2️⃣ Install Java 17 (Mandatory)

```bash
sudo apt install openjdk-17-jdk -y
java -version
```

✔️ SonarQube **will NOT start** with Java 8 or 11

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
\q
exit
```

---

### 6️⃣ Download & Setup SonarQube

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.3.79811.zip
sudo unzip sonarqube-9.9.3.79811.zip
sudo mv sonarqube-* sonarqube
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
