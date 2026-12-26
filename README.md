<div align="center">

# 🛡️ Hello, I'm Mohamed Elawady 👋

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=00F7FF&width=435&lines=Entry-Level+SOC+Analyst;AWS+Certified+Solutions+Architect;Network+Monitoring+and+Forensics;IoT+Security)](https://git.io/typing-svg)

### 🔐 **Entry-Level SOC Analyst | AWS Certified Solutions Architect | IoT Security**

[🚀 Projects](#projects) · [🎯 ATT&CK](#attack) · [🏆 Certifications](#certifications) · [🛠️ Skills](#skills) · [📬 Contact](#contact)

</div>

---

<img align="right" alt="Cybersecurity" width="300" src="https://cdn.dribbble.com/users/1162077/screenshots/3848914/programmer.gif">

> *"Security is not a product, but a process."* - Bruce Schneier

I'm an **electronics and communications engineer** moving into **security operations**. I build labs for **network monitoring**, **digital forensics** and **IoT**.

- 🎯 **Looking for:** Tier 1 SOC or junior security analyst roles
- 🔭 **Next goal:** detect and document an attack in my Security Onion lab
- 🎧 **Before this:** up to 500 customer contacts a month at Amazon, in Arabic and English, on rotating shifts
- 🌍 **Based in:** Egypt

<br clear="right"/>

---

<a id="projects"></a>

## 🚀 **Projects & Portfolio**

### 🔍 [Network Monitoring & Forensics Lab](https://github.com/SecArt1/digital-forensics-case-simulation)
**Three-VM Hyper-V lab for network monitoring, malware analysis and forensics**
- 📡 **Monitoring**: Security Onion records mirrored traffic from an isolated Windows 11 VM
- 🧪 **Analysis**: REMnux workstation with a dedicated evidence disk
- ✅ **Verified**: No internet access from the target, with Zeek connection and DNS logs captured

**Tech Stack**: `Security Onion` `Zeek` `REMnux` `Hyper-V` `PowerShell`

### 💾 [Partition Recovery & File Carving Lab](https://github.com/SecArt1/digital-forensics-partition-recovery-lab)
**Step-by-step lab for recovering a deleted partition**
- 🧱 **Setup**: Build a disk image and delete its partition
- 🔎 **Recovery**: Restore it with TestDisk
- 🗂️ **Carving**: Recover missing files with Foremost and Scalpel

**Tech Stack**: `TestDisk` `Foremost` `Scalpel` `Linux`

### 🏥 [BioTrack - IoT Health Monitoring Prototype](https://github.com/SecArt1/Bio-Track)
**Graduation project: ESP32 sensors, cloud backend and mobile app**
- 📟 **Firmware**: ESP32 with temperature, weight and bioimpedance sensors
- ☁️ **Cloud**: Firebase, plus an AWS IoT Core and Lambda bridge
- 📱 **Mobile App**: Flutter with Firebase login

**Tech Stack**: `ESP32` `C++` `AWS IoT Core` `Lambda` `Firebase` `Flutter`

### 🔌 [BioScan AD5941 PCB](https://github.com/SecArt1/BioScan-AD5941-Two-Layer-PCB-Module)
**Two-layer bioimpedance sensor board designed for low-cost manufacturing**

**Tech Stack**: `Altium Designer` `AD5941` `SPI`

### ☁️ [Serverless Image Processing](https://github.com/SecArt1/Serverless-Image-Processing-with-S3-and-Lambda)
**Event-driven image resizing and watermarking on AWS**

**Tech Stack**: `AWS CDK` `TypeScript` `S3` `Lambda` `API Gateway` `DynamoDB`

---

<a id="attack"></a>

## 🎯 **MITRE ATT&CK Practice**

Techniques I've run in my own Active Directory lab, with the defense for each:

| Technique | Name | Main defense |
|:---:|:---|:---|
| [T1557.001](https://attack.mitre.org/techniques/T1557/001/) | LLMNR/NBT-NS poisoning | Turn off LLMNR and NBT-NS, require SMB signing |
| [T1558.003](https://attack.mitre.org/techniques/T1558/003/) | Kerberoasting | Long random service account passwords, AES encryption |

> 📝 Write-ups aren't published yet. All testing was done in my own lab.

---

<a id="certifications"></a>

## 🏆 **Certifications & Credentials**

<div align="center">

[![AWS Solutions Architect Associate](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
[![AWS Cloud Practitioner](https://img.shields.io/badge/AWS-Cloud_Practitioner-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/certification/certified-cloud-practitioner/)
![OPSWAT OECA](https://img.shields.io/badge/OPSWAT-OECA-1D6BFC?style=for-the-badge)

</div>

---

<a id="skills"></a>

## 🛠️ **Technical Skills**

### 🔒 **Security Operations**
```yaml
Monitoring:             Security Onion, Zeek, Wireshark
Forensics and Malware:  TestDisk, Foremost, Scalpel, REMnux, Ghidra, radare2
Security Basics:        Network Security, Risk Assessment, Incident Response
Penetration Testing:    Nmap, Wireshark, Burp Suite, OWASP ZAP (Learning)
Network Analysis:       Packet Capture, Protocol Analysis, Traffic Monitoring
Security Tools:         Kali Linux, Metasploit (Lab Environment)
Vulnerability Assessment: OpenVAS, Nessus (Training)
```

### ☁️ **AWS Cloud (Certified Solutions Architect – Associate)**
```yaml
Core AWS Services:      EC2, S3, VPC, IAM, Lambda, API Gateway
Security Services:      CloudTrail, GuardDuty, Security Groups, NACLs
Serverless Computing:   Lambda Functions, DynamoDB, API Gateway
Infrastructure:         VPC Design, Security Groups, IAM Policies
Monitoring & Logging:   CloudWatch, CloudTrail, Cost Management
```

### 🌐 **IoT & Network Security**
```yaml
IoT Platforms:          ESP32, Arduino, Raspberry Pi
Protocols:              MQTT, HTTP/HTTPS, TCP/UDP, WiFi Security
Network Fundamentals:   TCP/IP, DNS, Routing and Switching Basics
Wireless Security:      WPA/WPA2, Network Segmentation
Device Security:        Firmware Updates, Secure Boot, Encryption
```

### 💻 **Programming & Development**
<p align="left">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" />
<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
<img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
</p>

### 🔧 **Security Tools & Platforms**
<p align="left">
<img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kali-linux&logoColor=white" />
<img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
<img src="https://img.shields.io/badge/Security_Onion-1F6FEB?style=for-the-badge" />
<img src="https://img.shields.io/badge/Hyper--V-0078D4?style=for-the-badge" />
<img src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" />
</p>

---

## 📈 **Education & Learning Journey**

### 🎓 **Academic Background**
```yaml
Degree: Electronics and Communications Engineering
Focus Areas:
  - Digital Signal Processing & Security
  - Network Communications & Protocols
  - Embedded Systems & IoT Security
  - Wireless Communications Security
  - Hardware Security & Cryptography
  - Circuit Design & Electronic Security
  
Current Status: Graduated (2025)
```

### 🏆 **Certifications Achieved**
- **AWS Certified Solutions Architect – Associate** ✅ (November 2025)
- **AWS Certified Cloud Practitioner** ✅ (May 2025)
- **OPSWAT OECA – Endpoint Security Certified Associate** ✅ (December 2022)

### 📜 **Training**
- **CISA Industrial Control Systems Cybersecurity** (online, September 2022)

### 📚 **Currently Learning**
- **CompTIA Security+** (In Progress)
- **Penetration Testing Fundamentals** (Self-Study)
- **Python for Security Automation** (Online Course)

---

## 🗂️ **More About My Work**

<details>
<summary><b>🎯 Focus areas</b></summary>
<br>

<table>
<tr>
<td width="50%">

### 🔐 **Cybersecurity Fundamentals**
- Network Security Monitoring
- Security Risk Assessment
- Incident Response Procedures
- Basic Penetration Testing
- Security Awareness Training
- Compliance Frameworks (NIST)

</td>
<td width="50%">

### ☁️ **Cloud Security (AWS)**
- AWS Core Services Security
- IAM Policies & Best Practices
- VPC Security Configuration
- CloudTrail & Monitoring
- Security Groups & NACLs
- Cost Optimization

</td>
</tr>
<tr>
<td width="50%">

### 🌐 **IoT Security**
- ESP32/Arduino Programming
- MQTT Protocol Security
- Basic Firmware Development
- WiFi Security Configuration
- Sensor Data Encryption
- Device Authentication

</td>
<td width="50%">

### 💻 **Development Skills**
- Secure Coding Practices
- Python Security Scripts
- Flutter Mobile Development
- API Security Basics
- Git Version Control
- Basic Cryptography

</td>
</tr>
</table>

</details>

<details>
<summary><b>📡 What I'm studying and running at home</b></summary>
<br>

### 🔬 **Active Study Areas**
```yaml
Network Security:
  - Traffic analysis with Security Onion and Zeek
  - Basic firewall configuration (pfSense)
  - Packet analysis with Wireshark
  
Cloud Security:
  - AWS security services exploration
  - IAM policy design and testing
  - VPC security group configuration
  
IoT Security:
  - ESP32 secure programming practices
  - MQTT security implementation
  - Basic cryptography for IoT devices
```

### 🛠️ **Home Lab Projects**
- **Security Onion Lab**: Monitored, isolated Windows VM for traffic and malware analysis
- **Active Directory Lab**: LLMNR poisoning and Kerberoasting, with mitigations
- **AWS Free Tier Projects**: Hands-on cloud security practice within free limits
- **IoT Security Testing**: ESP32 devices with various sensors for secure data collection
- **Security Tool Practice**: Kali Linux VM for ethical hacking skill development

### 📚 **Learning Platforms**
- **Cybrary**: Cybersecurity fundamentals, ethical hacking basics
- **A Cloud Guru**: AWS certification training, cloud security
- **TryHackMe**: Hands-on cybersecurity challenges and walkthroughs
- **YouTube Security Channels**: NetworkChuck, Professor Messer, John Hammond

</details>

<details>
<summary><b>🚀 Click to expand my learning roadmap</b></summary>

### 🎓 **Certification Goals**
- [x] AWS Solutions Architect Associate
- [ ] CompTIA Security+
- [ ] CompTIA Network+
- [ ] CISSP Associate (Long-term goal)

### 🔬 **Learning Projects**
- [ ] Complete TryHackMe Advent of Cyber challenges
- [x] Build a home security monitoring lab
- [ ] Detect and document an attack in the Security Onion lab
- [ ] Contribute to open-source security tools
- [ ] Complete 10+ CTF challenges

### 📖 **Knowledge Expansion**
- [ ] Complete Python for Security course
- [ ] Learn basic penetration testing methodology
- [ ] Study incident response procedures
- [ ] Explore cloud security automation

### 🏢 **Career Development**
- [ ] Secure entry-level cybersecurity position
- [ ] Join local cybersecurity meetups/groups
- [ ] Find a cybersecurity mentor
- [ ] Build professional security portfolio

</details>

<details>
<summary><b>📊 GitHub activity</b></summary>
<br>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=SecArt1&theme=tokyonight" alt="SecArt1's contribution streak"/>
</div>

</details>

---

<a id="contact"></a>

## 📬 **Let's Connect & Collaborate**

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamedelawady1/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamedelawady1@proton.me)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/invite/hacksmarter)

</div>

### 💬 **Open for Collaboration On:**
- 🔒 **Learning Projects** - IoT security, cloud security, network security
- 🏗️ **Study Groups** - Certification preparation, knowledge sharing
- 🎓 **Mentorship** - Seeking guidance from experienced professionals
- 🤝 **Entry-Level Opportunities** - Tier 1 SOC and junior security analyst roles

---

<div align="center">

### 🔐 **"Learning cybersecurity one project at a time"**

**Thanks for visiting my profile! I'm always eager to learn and collaborate with fellow security enthusiasts.**

![Visitor Count](https://visitor-badge.laobi.icu/badge?page_id=SecArt1.SecArt1)
[![GitHub followers](https://img.shields.io/github/followers/SecArt1?style=social)](https://github.com/SecArt1)

</div>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=60&section=footer"/>
</div>
