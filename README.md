# Hospital API

![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Entity Framework Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=white)

An ASP.NET Core Web API for managing hospital-related data, organized into controllers, data models, DTOs and services.

## Domain

- Hospitals and departments
- Doctors and staff
- Patients and appointments

## Getting started

Install the .NET 8 SDK and have a local SQL Server database available.

```bash
git clone https://github.com/VladiHack/HospitalAPI.git
cd HospitalAPI/Hospital/Hospital_API
dotnet restore
```

Review the database configuration in `Model/HospitalDbContext.cs` and the application's settings; configure it for your own local database before running. Do not commit credentials.

```bash
dotnet run --launch-profile http
```

If the local launch profile has a different name, use `dotnet run` with the Development environment. Swagger UI is registered in Development; visit `/swagger/index.html` at the local address printed in the console to explore the available endpoints.

## Project structure

| Directory | Purpose |
| --- | --- |
| `Controllers/` | HTTP API controllers |
| `Model/` | Domain entities and database context |
| `Dto/` | Data transfer objects |
| `Services/` | Application services |
| `AutoMapper/` | Mapping profiles |

This repository is intended for development and learning. Use synthetic data when experimenting with the hospital domain.

---

[More projects by Vladimir Boychev](https://github.com/VladiHack)
