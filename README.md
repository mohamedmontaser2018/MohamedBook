# MohamedBook – ASP.NET Core MVC CRUD

A clean **ASP.NET Core MVC** application with **Entity Framework Core** and **SQL Server** that manages book categories with full Create / Read / Update / Delete, server-side validation and toast notifications.

![.NET](https://img.shields.io/badge/.NET_6-512BD4?logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

## Features
- MVC pattern: `CategoryController` with Index, Create, Edit and Delete actions
- EF Core `ApplicationDbContext`, code-first **migrations**
- Model validation (data annotations + custom rule that name and display order differ)
- `TempData` success notifications rendered by a shared `_Notification` partial
- Bootswatch theme on Bootstrap 5

## Run
1. Set `ConnectionStrings:DefaultConnection` in `appsettings.json` to your SQL Server instance.
2. Apply the migrations and start:
```bash
dotnet ef database update
dotnet run
```
