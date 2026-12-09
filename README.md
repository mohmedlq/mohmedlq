# Mohamed Issa 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:239120&height=220&section=header&text=Mohamed%20Issa&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Backend%20Developer%20%7C%20C%23%20%7C%20ASP.NET%20Core&descAlignY=58&descSize=17" width="100%" />

**Building reliable software, from database architecture to user-facing applications.**

<br/>

<a href="https://github.com/mohmedlq">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/mohamed-ibrahim-issa-86b960372">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="mailto:Mohmedisa630@gmail.com">
<img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

</div>

---

## About Me

I'm a software developer focused on building complete applications and understanding the engineering behind them.

My primary stack is **C# and ASP.NET Core**, with experience developing full-stack applications using React and TypeScript.

I'm particularly interested in software architecture, database engineering, performance optimization, and system design.

I enjoy solving engineering problems, designing maintainable systems, and turning ideas into practical software.

## Tech Stack

**Backend & Frameworks**

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Databases**

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Tools & Infrastructure**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

**Engineering Practices**

`OOP` · `SOLID` · `Clean Architecture` · `Dependency Injection` · `REST APIs` · `Middleware` · `LINQ` · `Async/Await` · `Pagination` · `Projection` · `Caching` · `Database Design`

---

# Featured Projects

## 01. Nashat | نشاط

**AI-Powered School Activity Management Platform**

[![Live Application](https://img.shields.io/badge/Live_Application-239120?style=for-the-badge&logo=vercel&logoColor=white)](https://nashat-seven.vercel.app)
![Users](https://img.shields.io/badge/3,500%2B_Users-0F172A?style=for-the-badge)

Nashat is an AI-powered educational platform that helps school activity leaders create, manage, and document school activities and broadcasts.

What started as an idea evolved into a live application used in real educational environments.

**Key Features**

- AI-powered generation of school activity reports and broadcasts.
- Arabic-first interface with full RTL support.
- Structured AI responses with editable content.
- Multiple document layouts and themes.
- PDF generation, printing, and sharing.
- Activity planning and documentation.
- Evidence-image management.
- Backend-mediated AI integration.

**AI Processing Workflow**

```text
User Input
    |
    v
ASP.NET Core API
    |
    v
AI Integration
    |
    v
Structured JSON
    |
    v
Editable Content
    |
    v
PDF / Printing / Sharing
```

**Technology**

`React` · `TypeScript` · `ASP.NET Core` · `Generative AI` · `Gemini` · `Groq` · `Tailwind CSS`

---

## 02. Mowathib | مواظب

**Full-Stack School Attendance Management System**

[![Live Application](https://img.shields.io/badge/Live_Application-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://mowathib.mohmedisa630.workers.dev)

Mowathib is a comprehensive school attendance management system designed to digitize traditional attendance procedures and centralize administrative operations.

It provides school administrators and authorized staff with a unified platform for managing students, classes, attendance records, and academic periods.

**Core Features**

- Student and enrollment management.
- Daily and weekly attendance tracking.
- Attendance matrix and absence monitoring.
- Role-based access control.
- Dedicated workflows for administrators, attendance clerks, and representatives.
- Class and section assignments.
- Academic year and week management.
- Daily, weekly, and monthly reports.
- Excel report generation.
- Parent absence notifications through WhatsApp workflows.
- Student card request management.
- Multi-school data organization.

**System Architecture**

```text
┌──────────────────────────────┐
│        React Frontend        │
│                              │
│  React · TypeScript          │
│  TanStack Query              │
│  Tailwind CSS v4             │
└──────────────┬───────────────┘
               │ REST API
               ▼
┌──────────────────────────────┐
│       ASP.NET Core 9         │
│                              │
│  Clean Architecture          │
│  Application Services        │
│  Entity Framework Core       │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          PostgreSQL          │
└──────────────────────────────┘
```

**Engineering Highlights**

- Clean Architecture with separate Domain, Application, Infrastructure, and API layers.
- Relational database design using PostgreSQL.
- Entity Framework Core and Npgsql.
- School-level data isolation.
- Role-based and assignment-based access control.
- Pagination for large attendance datasets.
- DTO projections to minimize unnecessary data retrieval.
- Query optimization and reduced entity loading.
- Backend caching using `IMemoryCache`.
- Frontend server-state management with TanStack Query.
- Independent frontend and backend deployments.

**Technology**

Backend: `C#` · `ASP.NET Core 9` · `EF Core` · `PostgreSQL` · `Npgsql` · `Clean Architecture` · `IMemoryCache`

Frontend: `React` · `TypeScript` · `Vite` · `Tailwind CSS v4` · `TanStack Query` · `React Router` · `ExcelJS`

<sub>Note: Both frontend and backend source code are maintained in private repositories.</sub>

---

## Engineering Interests

| Area | Focus |
|:---|:---|
| Backend Engineering | API design, business logic, middleware, DI |
| Software Architecture | Clean Architecture, SOLID, separation of concerns |
| Database Engineering | Relational modeling, SQL, indexing, query optimization |
| Performance Engineering | Pagination, projections, caching |
| System Design | Scalability, maintainability, system boundaries |
| Full-Stack Development | React, TypeScript, API integration |

## What's Next?

Continuously improving my software engineering skills, with a growing focus on advanced backend engineering, distributed systems, and large-scale system design.

---

## Let's Connect

I'm always interested in connecting with developers, collaborating on interesting projects, and exploring new engineering challenges.

<div align="center">

<a href="https://github.com/mohmedlq">
<img src="https://img.shields.io/badge/GitHub-mohmedlq-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>
<br/>
<a href="https://www.linkedin.com/in/mohamed-ibrahim-issa-86b960372">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

<a href="mailto:Mohmedisa630@gmail.com">
<img src="https://img.shields.io/badge/Email-Mohmedisa630%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<br /><br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:239120,100:0F172A&height=110&section=footer" width="100%" />

</div>
