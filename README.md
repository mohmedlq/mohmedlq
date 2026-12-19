# Mohamed Issa 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:239120&height=220&section=header&text=Mohamed%20Issa&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Backend%20Developer%20%7C%20C%23%20%7C%20ASP.NET%20Core&descAlignY=58&descSize=17" width="100%" />

**Backend-focused developer building practical applications and reliable software systems.**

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

I'm a software developer focused on backend engineering, application architecture, and building complete software products.

My primary stack is **C# and ASP.NET Core**, with experience developing full-stack applications using React and TypeScript.

I have worked on real-world educational applications, covering the engineering process from database design and backend development to frontend integration and deployment.

My main engineering interests include:

- Backend architecture and API design.
- Relational database modeling and query optimization.
- Application performance and scalability.
- Maintainable codebases and separation of concerns.
- Building practical software that solves real problems.

I value understanding the engineering behind a system, not just making it work.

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

`OOP` · `SOLID` · `Clean Architecture` · `Dependency Injection` · `REST APIs` · `Middleware` · `LINQ` · `Async/Await` · `Pagination` · `DTO Projections` · `Caching` · `Database Design` · `Query Optimization`

---

# Featured Projects

## 01. Mowathib | مواظب

**Full-Stack School Attendance Management System**

<a href="https://mowathib.mohmedisa630.workers.dev">
<img src="https://img.shields.io/badge/Live_Application-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
</a>

Mowathib is a school attendance and administrative management system designed to digitize traditional attendance procedures and centralize school operations.

The platform provides administrators and authorized school staff with dedicated workflows for managing students, attendance, classes, and academic periods.

### Core Features

- Student and enrollment management.
- Daily and weekly attendance tracking.
- Attendance matrix and absence monitoring.
- Role-based access control.
- Dedicated workflows for administrators, attendance clerks, and student representatives.
- Class and section assignments.
- Academic year and week management.
- Student attendance history.
- Student notes with positive, negative, and custom categories.
- Daily, weekly, and monthly reporting.
- Excel report generation.
- Parent absence-notification workflows.
- Student card request management.
- School-scoped data organization.

### System Architecture

```text
┌────────────────────────────────────┐
│           React Frontend           │
│                                    │
│  React · TypeScript                │
│  TanStack Query                    │
│  React Router · Tailwind CSS v4    │
└─────────────────┬──────────────────┘
                  │
                  │ REST API
                  ▼
┌────────────────────────────────────┐
│          ASP.NET Core 9            │
│                                    │
│  API Layer                         │
│  Application Layer                 │
│  Domain Layer                      │
│  Infrastructure Layer              │
│                                    │
│  Entity Framework Core             │
│  Dependency Injection               │
│  Middleware · IMemoryCache         │
└─────────────────┬──────────────────┘
                  │
                  ▼
┌────────────────────────────────────┐
│          PostgreSQL                │
│                                    │
│  Supabase · Npgsql                 │
└────────────────────────────────────┘
```

### Engineering Highlights

**1. Clean Architecture**

Organized the backend into separate Domain, Application, Infrastructure, and API layers to improve separation of concerns and maintainability.

**2. Database Engineering**

Designed and implemented a relational data model using PostgreSQL, Entity Framework Core, and Npgsql.

**3. Performance Optimization**

Addressed large attendance queries by introducing pagination and DTO projections, reducing unnecessary entity loading and data transfer.

**4. Caching**

Implemented backend caching with `IMemoryCache`, using different expiration strategies according to data volatility.

**5. Access Control**

Implemented role-based and assignment-based access control for administrators, attendance clerks, and representatives.

**6. Frontend Server-State Management**

Used TanStack Query to manage API data fetching, caching, synchronization, and loading states.

**7. Error Handling**

Implemented centralized exception handling through backend middleware.

**8. Independent Deployment**

Maintained independently deployed frontend and backend applications.

### Technology

**Backend:** `C#` · `ASP.NET Core 9` · `EF Core` · `PostgreSQL` · `Npgsql` · `Clean Architecture` · `IMemoryCache`

**Frontend:** `React` · `TypeScript` · `Vite` · `Tailwind CSS v4` · `TanStack Query` · `React Router` · `ExcelJS`

**Infrastructure:** `Supabase` · `Cloudflare Workers` · `Somee`

<sub>The frontend is publicly accessible. The backend and frontend source repositories are private.</sub>

---

## 02. Nashat | نشاط

**AI-Powered School Activity Management Platform**

<a href="https://nashat-seven.vercel.app">
<img src="https://img.shields.io/badge/Live_Application-239120?style=for-the-badge&logo=vercel&logoColor=white" />
</a>

![Users](https://img.shields.io/badge/3,500%2B_Reported_Users-0F172A?style=for-the-badge)

Nashat is an AI-powered educational platform that helps school activity leaders create, organize, and document school activities and broadcasts.

The platform transforms activity preparation and documentation into a more structured process through AI-assisted content generation and document creation.

### Core Features

- AI-powered generation of school activity reports and broadcasts.
- Arabic-first interface with full RTL support.
- Structured AI-generated responses.
- Editable generated content.
- Multiple document layouts and themes.
- PDF generation, printing, and sharing.
- Activity planning and documentation.
- Evidence-image management.
- Backend-mediated AI integration.

### AI Processing Workflow

```text
       User Input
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

### Engineering Highlights

- Integrated AI functionality through a backend API instead of exposing provider credentials directly in the frontend.
- Designed structured AI responses to support predictable frontend rendering.
- Built an Arabic-first interface with RTL support.
- Integrated content editing and document-generation workflows.
- Developed a practical application for a real educational use case.

### Technology

`React` · `TypeScript` · `ASP.NET Core` · `Generative AI` · `Gemini` · `Groq` · `Tailwind CSS` · `Vercel`

---

## 03. Nisbati | نسبتي

**Saudi School Grade Calculator**

Nisbati is an educational platform designed to help students calculate, understand, and track their academic grades.

It provides a straightforward interface for entering school grades and calculating academic averages across different educational stages in Saudi Arabia.

The platform focuses on making grade calculations easier to understand while giving students a clearer picture of their academic performance.

### MVP Features

- Support for primary, middle, and high school students.
- Grade entry organized by academic stage and term.
- Subject-based grade management, supporting up to 12 subjects.
- Automatic calculation of academic averages and percentages.
- High-school general percentage calculation.
- Dedicated interfaces for entering and reviewing grades.
- Browser-based data persistence using `localStorage`.

### The "كم أحتاج؟" Feature

**Academic Goal Calculator — Planned Extension**

"كم أحتاج؟" (How Much Do I Need?) is an additional feature intended to help students understand what grades they need to achieve a specific academic target.

The student selects a desired target, and the feature uses their existing grades and the applicable grading structure to estimate the marks required in the remaining academic components.

For example, a student who wants to reach a particular overall percentage can use the calculator to understand the performance needed in their remaining terms or subjects.

The goal is to turn grade calculation into a more useful academic planning tool.

<sub>This is a planned extension beyond the current MVP, not a claim that the complete feature is already implemented.</sub>

### Application Structure

```text
       Student
          │
          ▼
    Grade Entry UI
          │
          ▼
   Calculation Logic
          │
          ├──────────────┐
          ▼              ▼
   Academic Results   localStorage
          │
          ▼
    Results Display
```

### Technical Scope

Nisbati currently follows a frontend-only MVP approach.

- No backend API.
- No remote database.
- No user authentication.
- Grade information is stored in the browser using `localStorage`.
- Data is browser-specific and is not automatically synchronized between devices.

### Project Goals

- Simplify academic grade calculations.
- Support different school stages and grading structures.
- Present academic results clearly.
- Help students make more informed academic plans.
- Provide a foundation for future educational features.

---

## Engineering Interests

| Area | Focus |
|:---|:---|
| Backend Engineering | API design, business logic, middleware, dependency injection |
| Software Architecture | Clean Architecture, SOLID, separation of concerns |
| Database Engineering | Relational modeling, SQL, indexing, query optimization |
| Performance Engineering | Pagination, projections, caching |
| System Design | Scalability, maintainability, architectural trade-offs |
| Full-Stack Development | React, TypeScript, API integration |

## Current Focus

Continuously improving my software engineering skills, with particular interest in:

- Advanced ASP.NET Core development.
- Database performance and advanced SQL.
- Software architecture and system design.
- Backend testing and application reliability.
- Distributed systems and scalable applications.

---

## Let's Connect

I'm interested in connecting with developers, collaborating on meaningful projects, and exploring new engineering challenges.

<div align="center">

<a href="https://github.com/mohmedlq">
<img src="https://img.shields.io/badge/GitHub-mohmedlq-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>
<br/>

<a href="https://www.linkedin.com/in/mohamed-ibrahim-issa-86b960372">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<br/>

<a href="mailto:Mohmedisa630@gmail.com">
<img src="https://img.shields.io/badge/Email-Mohmedisa630%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:239120,100:0F172A&height=110&section=footer" width="100%" />

</div>
