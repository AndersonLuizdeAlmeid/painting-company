<div align="center">

# Painting Company

**End-to-end management platform for painting service companies — budgets, employees, financials, and lead tracking.**

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![GCP](https://img.shields.io/badge/Google_Cloud_Storage-files-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Tests](https://img.shields.io/badge/Tests-xUnit-passing-5C2D91?style=flat-square&logo=dotnet)](https://xunit.net/)

</div>

---

## About

Painting Company is a production-grade management platform built specifically for painting service businesses. It centralizes budget creation and sharing, employee and document management, financial tracking, and customer lead pipeline — all in one application.

> This repository is a public showcase. The source code is proprietary and kept in a private repository.

---

## Key Features

- **Budget management** — create itemized budgets with line items, status workflow (draft → sent → approved → rejected), and one-click PDF export
- **Budget sharing** — share budgets directly with customers via a shareable link or modal
- **Employee management** — register employees with full profile and document storage (GCP)
- **Employee documents** — upload and manage employee files (contracts, certifications, IDs) stored in Google Cloud Storage
- **Financial dashboard** — track revenues and expenses over time with profit analytics
- **Lead tracking** — manage potential customers through the sales pipeline
- **Unit tested** — core domain logic covered by xUnit tests

---

## Architecture
PaintingCompany
├── PaintingCompany.API # REST API — controllers, DI, configuration
├── PaintingCompany.Application # Use cases — services, DTOs, interfaces
├── PaintingCompany.Domain # Entities, enums, repository interfaces
├── PaintingCompany.Infrastructure # EF Core, repositories, Auth, GCP Storage
└── PaintingCompany.Tests # xUnit unit tests for core domain logic

Layered architecture following Dependency Inversion:
Controller → IService → Service → IRepository → EF Core → PostgreSQL
↘ IFileStorage → GCP Storage

---
## Tech Stack
| Layer | Technology |
|---|---|
| API | ASP.NET Core, C# |
| ORM | Entity Framework Core |
| Database | PostgreSQL |
| File Storage | Google Cloud Platform (GCP) Storage |
| Frontend | React 18, TypeScript, Vite |
| Auth | JWT Bearer |
| PDF Export | Client-side budget PDF generation |
| Tests | xUnit |
| Containerization | Docker |
| CI/CD | GitHub Actions → Docker Hub |
---
## Domain Modules
| Module | Responsibilities |
|---|---|
| `Budget` | Itemized budget creation, status workflow, PDF export, sharing |
| `Employee` | Employee registration and profile management |
| `EmployeeDocument` | Document upload and storage via GCP |
| `Revenue` | Revenue entry and tracking |
| `Expense` | Expense entry and tracking |
| `FinancialDashboard` | Profit, revenue, and expense analytics |
| `LeadCustomer` | Customer lead pipeline management |
---
## Budget Workflow
Draft → Sent to Customer → Approved
↘ Rejected

Each budget contains:
- Multiple line items (service, quantity, unit price)
- Status history
- Shareable view for the customer
- PDF export for printing or email delivery
---
## Test Coverage
PaintingCompany.Tests
├── Budgets/ BudgetTests.cs
├── Employees/ EmployeeTests.cs
├── EmployeeDocuments/ EmployeeDocumentTests.cs
└── LeadCustomers/ LeadCustomerTests.cs

---
## API Overview
POST /auth/login

GET /budgets
POST /budgets
PUT /budgets/{id}/status

GET /employees
POST /employees
GET /employees/{id}/documents
POST /employees/{id}/documents

POST /revenues
GET /revenues

POST /expenses
GET /expenses

GET /financial-dashboard

GET /lead-customers
POST /lead-customers

---
## Contact
**Anderson Luiz de Almeida** — Backend Developer | .NET · Clean Architecture · GCP

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anderson-luiz-almeida)
[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AndersonLuizdeAlmeid)
