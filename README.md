![header](https://capsule-render.vercel.app/api?type=waving&height=200&color=0:070b16,100:0cf7e9&text=Walter%20Mpho%20Heisi&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Senior%20.NET%20%26%20API%20Engineer&descAlignY=58&descSize=18)
<div align="center">

<img src="https://mphozazo.github.io/Walter-Heisi-Profile/walter-heisi.jpg" width="150" alt="Walter Mpho Heisi" />

# Walter Mpho Heisi

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&duration=3500&pause=1000&color=0CF7E9&center=true&vCenter=true&width=760&lines=I+build+backend+systems+that+stay+up;Senior+.NET+%26+API+Engineer+%7C+Technical+Lead;Legacy+to+cloud-native+since+1999)](https://git.io/typing-svg)

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0CF7E9?style=for-the-badge&logo=githubpages&logoColor=black)](https://mphozazo.github.io/Walter-Heisi-Profile/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/walter-heisi-3987b98/)
[![Email](https://img.shields.io/badge/Email-Get_in_touch-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mphozazo@gmail.com)
![Profile views](https://komarev.com/ghpvc/?username=Mphozazo&style=for-the-badge&color=blue)

</div>

---

## 👨‍💻 About me

Senior software engineer and technical lead, building enterprise systems for **banks, insurers and government** since **1999**. I specialise in **.NET and API engineering**, and in moving legacy Delphi and VB systems onto modern, cloud-ready platforms without breaking what the business relies on.

My focus is **reliability, performance, security and production stability**. I own systems end to end and mentor the developers around me.

- 🏦 Worked with **Standard Bank, ABSA, Investec, Avbob, GEMS, ESKOM**
- 🔄 Converted the **GEMS monolithic applications to microservices** (Ocelot gateway, downstream APIs, shared libraries)
- 🧱 Ported **80% of a VB.NET motor-insurance codebase to C#** with an API-based back end
- 📚 Currently learning: cloud-native systems, microservices and distributed system design
- 🎓 BSc in IT Computing (UNISA, in progress)
- 🗣️ English and Sesotho · 📍 South Africa 🇿🇦

---

## 🛠️ Skills & technologies

**Languages & frameworks**

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET Core](https://img.shields.io/badge/.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET MVC](https://img.shields.io/badge/ASP.NET_MVC-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white)
![Web API](https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Delphi](https://img.shields.io/badge/Delphi-AA0000?style=for-the-badge&logo=delphi&logoColor=white)
![VB.NET](https://img.shields.io/badge/VB.NET-6A5ACD?style=for-the-badge)

**Architecture:** REST API design · Microservices (Ocelot gateways) · DDD · Clean Architecture · SOLID · TDD · Event-driven design · Async programming

**Cloud & DevOps**

![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Octopus Deploy](https://img.shields.io/badge/Octopus_Deploy-2F93E0?style=for-the-badge&logo=octopusdeploy&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Databases**

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)

---

## 🔄 What I do: legacy to cloud-native

| 1. Legacy | → | 2. Modern .NET | → | 3. Cloud-native |
|---|---|---|---|---|
| Delphi, VB, monoliths | | .NET Core, clean architecture, tested APIs | | Microservices, observable, production-stable |

---

## 🚀 Featured project

### 📸 [WhatsApp Meter Reading Processing System](https://github.com/Mphozazo/Whatsapp-meter-reading-system)

A cloud-native, event-driven system that automates utility meter readings. A customer sends a photo over WhatsApp; the system reads it and passes it to billing.

```
Twilio WhatsApp → AWS Lambda → RabbitMQ → Python OCR → .NET billing
```

- **Reliable by design:** retries and dead-letter queues, idempotent webhook handling, serverless ingestion that absorbs traffic spikes
- **Polyglot services:** .NET Core billing microservice, Python OCR service
- **Data:** DynamoDB for audit trails, S3 for image storage
- **Stack:** `.NET Core` `Python` `AWS Lambda` `RabbitMQ` `DynamoDB` `S3` `Docker` `Twilio`

[![View project](https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mphozazo/Whatsapp-meter-reading-system)

---

## 💼 Career highlights

| Period | Where | What |
|---|---|---|
| 2021 – 2025 | Tshepang Business Solutions (Standard Bank, GEMS) | Technical lead; moved GEMS monoliths to microservices; ported a VB payment system to an MVC web UI |
| 2019 – 2021 | MiPrint Consulting (StanSure) | Ported 80% of VB.NET to C# with an API back end |
| 2019 | ABSA | Sped up long-running batch jobs with async programming; set up CI/CD |
| 2018 – 2019 | Fundi Capital | Built Azure microservices with .NET Core |
| 2013 – 2016 | Avbob | Technical lead on the policyholder web app; modernised to MVC |

Full history on my [portfolio site](https://mphozazo.github.io/Walter-Heisi-Profile/).

---

## 📊 GitHub stats

<div align="center">

[![Streak](https://streak-stats.demolab.com/?user=Mphozazo&theme=tokyonight&hide_border=true)](https://git.io/streak-stats)

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Mphozazo&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mphozazo&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

</div>

---

## 📜 Certificates

- **Docker Crash Course for busy DevOps and Developers**, Udemy (2026) · [View certificate](https://www.udemy.com/certificate/UC-62489942-2d4c-4b84-9b99-1b4e3f0bcedf/)

---

<div align="center">

### Looking for a senior engineer to own, modernise or stabilise a .NET system?

[![Email me](https://img.shields.io/badge/Email_me-mphozazo@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mphozazo@gmail.com)

⭐ *Building reliable, scalable, high-performance .NET backend systems.* ⭐

</div>
