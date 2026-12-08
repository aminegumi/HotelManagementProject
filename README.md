# Hotel Management System

C# Windows Forms application targeting .NET 8 on Windows, with database connectivity and an email-service component.

## Components
- [Project file](HotelRes1.csproj)
- DbConnector.cs, EmailService.cs
- Form/, User Control/, Resources/

## Build prerequisites
Windows, .NET 8 SDK and a suitable development environment for Windows Forms. The project references an AMRConnector.dll through a machine-specific relative path; provide a redistributable dependency or replace that reference before a reproducible build is possible. Database and email configuration must be reviewed and supplied securely.

## Status
Educational project. Build, database setup and functionality have not been independently verified. Do not expose credentials or real guest data.
