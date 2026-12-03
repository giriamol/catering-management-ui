# Catering Management System

## Project Overview

The Catering Management System is a full-stack web application developed using ASP.NET Core Web API, React, and SQL Server.

The application follows a **Monolithic Architecture**, where the business logic, API controllers, services, and data access layers are maintained within a single backend application.

The system is designed to manage catering business operations through a centralized application, providing a structured and maintainable solution.

## Architecture

This application follows a Monolithic Architecture with a layered structure.

- **Presentation Layer:** React-based user interface.
- **API Layer:** ASP.NET Core Web API controllers.
- **Business Layer:** Services containing business logic.
- **Data Access Layer:** Repository pattern for database operations.
- **Database Layer:** SQL Server with Entity Framework Core.

## Technologies Used

### Backend
- C#
- ASP.NET Core Web API
- .NET Core
- Entity Framework Core
- SQL Server
- LINQ
- Repository Pattern
- Dependency Injection
- REST APIs

### Frontend
- React
- TypeScript
- JavaScript
- HTML
- CSS
- Bootstrap

## Key Features

- Catering Management
- Customer Management
- Order Management
- Menu Management
- REST API Integration
- Database Operations
- Input Validation
- Exception Handling

## Project Structure

```text
CateringManagement/
├── Controllers/
├── Interfaces/
├── Services/
├── Repositories/
├── Models/
├── DTOs/
├── Data/
├── ReactUI/
└── README.md
```

## Getting Started

1. Clone the repository.
2. Open the backend solution in Visual Studio.
3. Configure the SQL Server connection string.
4. Restore the NuGet packages.
5. Run database migrations if required.
6. Start the ASP.NET Core application.
7. Run the React frontend application.

## Author

Amol Prakash Giri

Full Stack Developer | C# | .NET Core | React | SQL Server
