# Mohamed Issa 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:239120&height=230&section=header&text=Mohamed%20👋&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Backend%20Developer%20%7C%20C%23%20%7C%20ASP.NET%20Core%20%7C%20React&descAlignY=56&descSize=17" width="100%"/>

### Building software from the database to the interface.

Backend-focused developer building real-world applications with **C#, ASP.NET Core, relational databases, and React**.

<a href="https://github.com/mohmedlq">
<img src="https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/mohamed-ibrahim-issa-86b960372">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:Mohmedisa630@gmail.com">
<img src="https://img.shields.io/badge/Email-239120?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</div>

---

## About Me

I enjoy turning ideas into complete software systems — from **database design and business logic to REST APIs, frontend applications, and deployment**.

My primary focus is backend development with C# and ASP.NET Core, while building full-stack applications using React and TypeScript.

I'm particularly interested in software architecture, database engineering, performance optimization, and understanding how different components work together to create reliable systems.

### Current Focus

- Designing maintainable backend architectures.
- Building production-oriented REST APIs.
- Advanced relational database design and SQL.
- Clean Architecture, SOLID, and Dependency Injection.
- React and TypeScript application development.
- Database query optimization and caching.
- System design and scalable application development.

---

## Tech Stack

### Backend

<img src="https://skillicons.dev/icons?i=cs,dotnet,visualstudio,postman" />

<p>
<img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/Entity%20Framework%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/REST%20APIs-0F172A?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Clean%20Architecture-239120?style=for-the-badge"/>
</p>

### Frontend

<img src="https://skillicons.dev/icons?i=react,ts,js,html,css,tailwind,vite" />

<p>
<img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white"/>
<img src="https://img.shields.io/badge/React%20Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white"/>
</p>

### Databases

<img src="https://skillicons.dev/icons?i=postgres,mysql" />

<p>
<img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/Entity%20Framework%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/ADO.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/Npgsql-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
</p>

### Tools & Deployment

<img src="https://skillicons.dev/icons?i=git,github,docker,cloudflare,vercel,supabase" />

### Engineering Concepts

`OOP` `SOLID` `Clean Architecture` `3-Tier Architecture` `Dependency Injection` `Middleware` `LINQ` `Async/Await` `Pagination` `Projection` `Caching` `Database Design`

---

# Selected Projects

## 01 — Nashat | نَشَاط

**AI-Powered School Activity Management Platform**

<img src="https://img.shields.io/badge/LIVE-239120?style=flat-square"/> <img src="https://img.shields.io/badge/3,500%2B%20Users-0F172A?style=flat-square"/>

Nashat is an AI-powered platform designed to help school activity leaders create, manage, and document educational activities.

Users can describe an activity or a school broadcast and transform their ideas into structured, editable content using AI.

The project evolved from an initial idea into a live platform used in real educational environments.

### Key Features

- AI-generated school activity reports and broadcasts.
- Arabic-first interface with full RTL support.
- Structured AI responses and editable content.
- Multiple document layouts and themes.
- PDF generation and printing.
- Evidence-image management.
- Activity planning and documentation.
- Backend-mediated AI integration.

### AI Workflow

```text
User Description
      │
      ▼
ASP.NET Core API
      │
      ▼
AI Integration
      │
      ▼
Structured JSON
      │
      ▼
Editable Content
      │
      ▼
PDF / Printing / Sharing
```

### Technology Stack

`React` `TypeScript` `ASP.NET Core` `Generative AI` `Gemini` `Groq` `Tailwind CSS`

<div align="center">
<a href="https://nashat-seven.vercel.app">
<img src="https://img.shields.io/badge/Explore%20Live%20Application-239120?style=for-the-badge&logo=vercel&logoColor=white"/>
</a>
</div>

*Main application source code is private.*

---

## 02 — Mowathib | مواظب

**Full-Stack School Attendance Management System**

Mowathib is a comprehensive school attendance management platform built to digitize traditional attendance procedures and centralize school administrative operations.

The system provides school administrators and authorized staff with a unified environment for managing students, classes, attendance records, academic periods, and administrative workflows.

### Core Features

- Student and enrollment management.
- Daily and weekly attendance tracking.
- Attendance matrix and absence monitoring.
- Role-based accounts and permissions.
- Administrator, attendance clerk, and representative workflows.
- Class and section assignments.
- Academic year and week management.
- Daily, weekly, and monthly reports.
- Excel report generation.
- Parent absence notifications through WhatsApp workflows.
- Student card request management.
- Multi-school data organization.

### System Architecture

```text
┌─────────────────────────────┐
│       React Frontend        │
│                             │
│  React · TypeScript         │
│  TanStack Query             │
│  Tailwind CSS v4            │
└──────────────┬──────────────┘
               │ REST API
               ▼
┌─────────────────────────────┐
│      ASP.NET Core 9         │
│                             │
│  Clean Architecture         │
│  Application Services       │
│  EF Core                    │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         PostgreSQL          │
└─────────────────────────────┘
```

### Engineering Highlights

- Clean Architecture with separate Domain, Application, Infrastructure, and API layers.
- Relational database design using PostgreSQL.
- Entity Framework Core and Npgsql.
- School-level data isolation.
- Role-based and assignment-based access control.
- Pagination for large attendance datasets.
- DTO projections to minimize unnecessary data retrieval.
- Query optimization and reduced entity loading.
- Backend caching with `IMemoryCache`.
- Frontend server-state management with TanStack Query.
- Independent frontend and backend deployments.

### Technology Stack

**Backend**

`C#` `ASP.NET Core 9` `EF Core` `PostgreSQL` `Npgsql` `Clean Architecture` `IMemoryCache`

**Frontend**

`React` `TypeScript` `Vite` `Tailwind CSS v4` `TanStack Query` `React Router` `ExcelJS`

### Project Repositories

<div align="center">

<a href="https://github.com/mohmedlq/Mowathib-Backend">
<img src="https://img.shields.io/badge/Backend%20Repository-0F172A?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://github.com/mohmedlq/Mowathib-Frontend">
<img src="https://img.shields.io/badge/Frontend%20Repository-0F172A?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br/>
<a href="https://github.com/mohmedlq/Mowathib-Backend">
<img src="https://img.shields.io/badge/Backend%20API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
</a>

<a href="https://mowathib.mohmedisa630.workers.dev">
<img src="https://img.shields.io/badge/Live%20Frontend-F38020?style=for-the-badge&logo=cloudflare&logoColor=white"/>
</a>

</div>

---

## 03 — DVLD | Driving & Vehicle License Department

**A Modern Web-Based Licensing Management System**

<img src="https://img.shields.io/badge/Backend%20Implemented-239120?style=flat-square"/> <img src="https://img.shields.io/badge/Frontend%20In%20Progress-F59E0B?style=flat-square"/>

DVLD is a web-based system designed to digitize the operations of a driving and vehicle licensing department.

It models complex licensing workflows, including applicants, applications, examinations, license issuance, renewals, and international licensing services.

This project is a web evolution of an earlier desktop licensing system, redesigned around modern backend architecture and web application technologies.

### Core Modules

- Applicant and person management.
- Licensing application management.
- License issuance, renewal, and replacement.
- Driving examination management.
- International driving licenses.
- Detained license management.
- Business rule validation.
- Centralized relational data management.

### Backend Architecture

The backend follows Clean Architecture to separate business logic, application services, API responsibilities, and infrastructure concerns.

```text
┌─────────────────────────────┐
│         DVLD API            │
│       ASP.NET Core 9        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Application Layer      │
│                             │
│  Contracts · Services       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         Domain Layer        │
│                             │
│       Business Rules        │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│      Infrastructure         │
│                             │
│  EF Core · Data Access      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         SQL Server          │
└─────────────────────────────┘
```

### Engineering Highlights

- Clean Architecture.
- Separation of concerns.
- Dependency Inversion.
- Dependency Injection.
- Centralized middleware pipeline.
- DTO-based application contracts.
- Entity Framework Core.
- Business rule validation.
- Maintainable and extensible application structure.

### Technology Stack

`C#` `.NET 9` `ASP.NET Core Web API` `Entity Framework Core` `SQL Server` `Clean Architecture`

### Development Status

**Backend:** Implemented.

**Frontend:** Currently under development.

<a href="https://github.com/mohmedlq/DVLD_Backend">
<img src="https://img.shields.io/badge/Backend%20Repository-0F172A?style=for-the-badge&logo=github&logoColor=white"/>
</a>

---

## Engineering Interests

I care about more than making applications work. I focus on understanding the engineering decisions behind them.

| Area | Focus |
|---|---|
| Backend Engineering | API design, business logic, middleware, DI |
| Software Architecture | Clean Architecture, SOLID, separation of concerns |
| Database Engineering | Relational modeling, SQL, indexing, query optimization |
| Performance | Pagination, projections, caching |
| Full-Stack Development | React, TypeScript, API integration |
| System Design | Maintainability, scalability, system boundaries |

---

## What's Next?

Continuing to grow as a backend-focused full-stack developer, with a particular interest in building robust software systems and understanding the architecture behind them.

My long-term direction is toward advanced backend engineering, distributed systems, and large-scale system design.

---

## Let's Connect

<div align="center">

<a href="https://github.com/mohmedlq">
<img src="https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/mohamed-ibrahim-issa-86b960372">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:Mohmedisa630@gmail.com">
<img src="https://img.shields.io/badge/Email-Mohmedisa630%40gmail.com-239120?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:239120,100:0F172A&height=110&section=footer" width="100%"/>

</div>
