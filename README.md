# Azure Secure Web Architecture with Application Gateway & WAF

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![ARM](https://img.shields.io/badge/ARM-Templates-orange?style=for-the-badge)
![WAF](https://img.shields.io/badge/WAF-v2-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

---

## 📌 Overview

This project demonstrates how to build a **secure, scalable, and highly available web application architecture** on Microsoft Azure using **Azure Application Gateway (WAF v2)**.

The solution protects web applications against common web attacks, intelligently routes incoming requests based on URL paths, distributes traffic across backend resources, and automates deployment using ARM Templates.

---

## 🎯 Project Objectives

- Build a secure Azure web architecture.
- Protect applications using Azure Web Application Firewall (OWASP 3.2).
- Implement intelligent Path-Based Routing.
- Improve availability using Internal Load Balancer.
- Deploy infrastructure using Infrastructure as Code (ARM Templates).

---

# 🏗 Architecture

> **Architecture Diagram**

<p align="center">

(Add Architecture Diagram Here)

</p>

---

# 🚀 Traffic Flow

Internet

↓

Azure DNS

↓

Public IP

↓

Azure Application Gateway (WAF v2)

↓

Path-Based Routing

↓

Internal Load Balancer

↓

Backend Virtual Machines

↓

Response to Client

---

# 🔐 Security Features

✅ Azure Application Gateway (WAF v2)

✅ OWASP 3.2 Managed Rules

✅ Layer 7 Traffic Inspection

✅ Backend Health Probes

✅ Secure Request Routing

---

# ⚙ Azure Services Used

- Azure Application Gateway
- Azure Web Application Firewall (WAF v2)
- Azure DNS
- Internal Load Balancer
- Virtual Network
- Backend Virtual Machines
- Public IP Address
- Health Probes
- ARM Templates

---

# 📂 Repository Structure

```
.
├── ARM
│   ├── template.json
│   └── parameters.json
│
├── Bicep
│
├── Documentation
│   ├── Project Documentation.pdf
│   └── Architecture Diagram.png
│
├── Demo
│   └── Demo Video (Google Drive)
│
└── README.md
```

---

# 🛠 Technologies

| Category | Technology |
|----------|------------|
| Cloud | Microsoft Azure |
| Security | Azure WAF v2 |
| Networking | Application Gateway |
| DNS | Azure DNS |
| Load Balancing | Internal Load Balancer |
| IaC | ARM Templates |

---

# ✨ Key Features

- Secure Enterprise Architecture
- Path-Based Routing
- Backend Health Monitoring
- High Availability
- Azure DNS Integration
- Infrastructure as Code
- Scalable Design

---

# 🎥 Demo Video

(https://drive.google.com/drive/folders/1B90mXYZEL3T4VIceQ750IcpUqlFCrpz0?usp=sharing)

---

# 📈 Future Improvements

- HTTPS with SSL Certificates
- Azure Key Vault
- Azure Monitor
- Application Insights
- GitHub Actions CI/CD
- Azure Front Door

---

# 👨‍💻 Author

**Mostafa Alfaz**

Cloud & Azure Engineer

LinkedIn: (Your Profile)

GitHub: (Your GitHub)
