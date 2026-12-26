<div align="center">

<img src="assets/header.svg" width="100%" alt="Osama Mattar — Backend Developer" />

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Site-FF6A13?style=for-the-badge&logo=vercel&logoColor=0A0A0A&labelColor=151515&color=FF6A13)](https://osamamattar-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-151515?style=for-the-badge&logo=linkedin&logoColor=FF6A13)](https://www.linkedin.com/in/osama-mattar-86511b341)
[![Email](https://img.shields.io/badge/Email-osamamattar390-151515?style=for-the-badge&logo=gmail&logoColor=FF6A13)](mailto:osamamattar390@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-151515?style=for-the-badge&logo=adobeacrobatreader&logoColor=FF6A13)](https://osamamattar-portfolio.vercel.app/Osama_Mattar_Resume%202026.pdf)

[Portfolio](https://osamamattar-portfolio.vercel.app/) &nbsp;·&nbsp; [Hadarny Online](#-flagship-project) &nbsp;·&nbsp; [Live Apps](#-live-in-production) &nbsp;·&nbsp; [All Projects](#-other-projects) &nbsp;·&nbsp; [Contact](#-contact)

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_about_dark.svg" />
  <img src="assets/sec_about_light.svg" width="100%" alt="About Me" />
</picture>

</div>

I'm a Computer Science student at **Shorouk Academy** (`2024–2028`) and a **Backend Developer** building secure, testable systems with **C#, ASP.NET Core, SQL Server, and PostgreSQL**.

- 🌐 **Portfolio:** [osamamattar-portfolio.vercel.app](https://osamamattar-portfolio.vercel.app/)
- 👨‍🏫 **Leading:** Technical Lead for the Backend Intern team at **DevOra** (LMS platform)
- 💼 **Freelance:** Built features for **Evidex** (multi-tenant delivery-dispute platform) and **Clinic Flow**
- 🧪 **Focus:** Clean Architecture, database-level tenant isolation, and reliable automated testing

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_stack_dark.svg" />
  <img src="assets/sec_stack_light.svg" width="100%" alt="Tech Stack" />
</picture>

![C#](https://img.shields.io/badge/C%23-151515?style=for-the-badge&logo=csharp&logoColor=FF6A13)
![.NET](https://img.shields.io/badge/.NET_8_%2F_10-151515?style=for-the-badge&logo=dotnet&logoColor=FF6A13)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-151515?style=for-the-badge&logo=dotnet&logoColor=FF6A13)
![EF Core](https://img.shields.io/badge/EF_Core-151515?style=for-the-badge&logo=dotnet&logoColor=FF6A13)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-151515?style=for-the-badge&logo=postgresql&logoColor=FF6A13)
![SQL Server](https://img.shields.io/badge/SQL_Server-151515?style=for-the-badge&logo=microsoftsqlserver&logoColor=FF6A13)
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-151515?style=for-the-badge&logoColor=FF6A13)
![CQRS + MediatR](https://img.shields.io/badge/CQRS_%2B_MediatR-151515?style=for-the-badge&logoColor=FF6A13)
![Hangfire](https://img.shields.io/badge/Hangfire-151515?style=for-the-badge&logoColor=FF6A13)
![JWT + Identity](https://img.shields.io/badge/JWT_%2B_Identity-151515?style=for-the-badge&logo=jsonwebtokens&logoColor=FF6A13)
![xUnit](https://img.shields.io/badge/xUnit-151515?style=for-the-badge&logoColor=FF6A13)
![Swagger](https://img.shields.io/badge/Swagger-151515?style=for-the-badge&logo=swagger&logoColor=FF6A13)
![Docker](https://img.shields.io/badge/Docker-151515?style=for-the-badge&logo=docker&logoColor=FF6A13)
![Angular](https://img.shields.io/badge/Angular-151515?style=for-the-badge&logo=angular&logoColor=FF6A13)
![Git](https://img.shields.io/badge/Git-151515?style=for-the-badge&logo=git&logoColor=FF6A13)

</div>

<a id="-flagship-project"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_flagship_dark.svg" />
  <img src="assets/sec_flagship_light.svg" width="100%" alt="Flagship Project" />
</picture>

</div>

### 📲 [Hadarny Online — Multi-Tenant Attendance SaaS](https://osamamattar-portfolio.vercel.app/projects/hadarny)

> Attendance SaaS for Egyptian tutoring centers and private tutors: QR check-in, one-tap WhatsApp parent links, Super Admin & Academy dashboards, and a student mobile app.

| Area | Details |
|---|---|
| **Backend** | `ASP.NET Core 10`, `EF Core`, `Hangfire`, `JWT`, injectable Cairo clock |
| **Database** | `PostgreSQL` with database-level **Row-Level Security (RLS)** per tenant |
| **Quality** | **1,400+ automated tests** (`dotnet test`) & CI dependency scanning |
| **Clients** | `Angular` web dashboards & `Flutter` student app (AI-assisted under my review) |

```mermaid
flowchart LR
    A[Angular & Flutter] --> B[ASP.NET Core 10 API]
    B --> C[EF Core + RLS]
    C --> D[(PostgreSQL)]
    E[Hangfire Jobs] --> B
```

<sub>Status: Pilot-ready (demo data). Private repo — architecture walkthrough & demo video available on the <a href="https://osamamattar-portfolio.vercel.app/projects/hadarny">portfolio case study</a>.</sub>

<a id="-live-in-production"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_live_dark.svg" />
  <img src="assets/sec_live_light.svg" width="100%" alt="Live in Production" />
</picture>

</div>

| Project | Highlights | Links |
|---|---|---|
| 🛍️ **MegaMatter E-Commerce** | 11-table order lifecycle, Repository + Unit of Work, PayPal API v2, Identity admin dashboard | [Live](https://megamatter.runasp.net) · [Code](https://github.com/Osama-matter/E-Commers-MVC) · [Case Study](https://osamamattar-portfolio.vercel.app/projects/megamatter) |
| 🎓 **Mattar.dev (LMS)** | Clean Architecture, timed auto-graded quizzes, Fawaterak payments, branded PDF certificates | [Live](https://mattar-dev.vercel.app) · [Code](https://github.com/Osama-matter/Educational_Platform) · [Case Study](https://osamamattar-portfolio.vercel.app/projects/lms) |
| 🌊 **AquaCheck** | Digital check-in & records platform for a dive center with e-signatures and PDF generation | [Live](https://aquacheckdigitalplatform.runasp.net/) · [Code](https://github.com/Osama-matter/AquaCheck-Digital-Platform) · [Case Study](https://osamamattar-portfolio.vercel.app/projects/aquacheck) |
| 🏥 **Mattar Clinic** | Clinic management system for organizing appointments and daily clinic workflows | [Live](https://mattarclinic.vercel.app/) · [Case Study](https://osamamattar-portfolio.vercel.app/projects/mattar-clinic) |

<a id="-other-projects"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_projects_dark.svg" />
  <img src="assets/sec_projects_light.svg" width="100%" alt="Other Projects" />
</picture>

</div>

| Project | Architecture & Focus | Stack |
|---|---|---|
| 🏭 [**Industrix Inventory Service**](https://github.com/Osama-matter/Industrix) | 30 REST endpoints across 5 Clean Architecture layers ([Case Study](https://osamamattar-portfolio.vercel.app/projects/industrix)) | `ASP.NET Core 8` `EF Core` `SQL Server` |
| 🏨 [**Hotel Booking API**](https://github.com/Osama-matter/Hotel-Bokking-System) | Reservation CRUD, JWT + role-based access, repository pattern | `ASP.NET Core` `JWT` `EF Core` |
| 🍔 [**Food Delivery System**](https://github.com/Osama-matter/Delivery-System) | Clean Architecture + CQRS, JWT + RBAC, order & delivery lifecycle | `ASP.NET Core 8` `EF Core` `SQL Server` |

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_stats_dark.svg" />
  <img src="assets/sec_stats_light.svg" width="100%" alt="GitHub Stats" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Osama-matter&hide_border=true&background=0A0A0A&border=2A2A2A&stroke=2A2A2A&ring=FF6A13&fire=FF6A13&currStreakNum=F5F5F5&sideNums=F5F5F5&currStreakLabel=FF6A13&sideLabels=A3A3A3&dates=A3A3A3" />
  <img src="https://streak-stats.demolab.com?user=Osama-matter&hide_border=true&background=FFFFFF&border=E5E5E5&stroke=E5E5E5&ring=FF6A13&fire=FF6A13&currStreakNum=0A0A0A&sideNums=0A0A0A&currStreakLabel=FF6A13&sideLabels=525252&dates=525252" alt="GitHub Streak" />
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Osama-matter&show_icons=true&hide_border=false&bg_color=0A0A0A&border_color=2A2A2A&title_color=FF6A13&icon_color=FF6A13&text_color=F5F5F5" />
  <img src="https://github-readme-stats.vercel.app/api?username=Osama-matter&show_icons=true&hide_border=false&bg_color=FFFFFF&border_color=E5E5E5&title_color=FF6A13&icon_color=FF6A13&text_color=171717" height="170" alt="GitHub Stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Osama-matter&layout=compact&hide_border=false&bg_color=0A0A0A&border_color=2A2A2A&title_color=FF6A13&text_color=F5F5F5" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Osama-matter&layout=compact&hide_border=false&bg_color=FFFFFF&border_color=E5E5E5&title_color=FF6A13&text_color=171717" height="170" alt="Top Languages" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider_dark.svg" />
  <img src="assets/divider_light.svg" width="100%" alt="" />
</picture>

<a id="-contact"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/sec_contact_dark.svg" />
  <img src="assets/sec_contact_light.svg" width="100%" alt="Let Us Work Together" />
</picture>

Open to **Backend Developer (.NET)** roles where clean architecture, database integrity, and automated testing matter.

[![Portfolio](https://img.shields.io/badge/Portfolio-osamamattar-FF6A13?style=for-the-badge&logo=vercel&logoColor=0A0A0A&labelColor=151515&color=FF6A13)](https://osamamattar-portfolio.vercel.app/)
[![Email](https://img.shields.io/badge/Email_Me-151515?style=for-the-badge&logo=gmail&logoColor=FF6A13)](mailto:osamamattar390@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Connect-151515?style=for-the-badge&logo=linkedin&logoColor=FF6A13)](https://www.linkedin.com/in/osama-mattar-86511b341)

</div>
