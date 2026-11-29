# Makanak - Peer-to-Peer Real Estate Marketplace

Makanak is a peer-to-peer real estate marketplace platform built with .NET 10 and React.js. It connects property owners and renters through a complete booking lifecycle, secure online payments, real-time notifications, and dispute management.

## Key Features

- Property Listings and Search: Supports dynamic filtering, sorting, and pagination across property listings.
- Booking State Machine: Manages reservations across Pending, Payment, Check-In, and Completed stages with strict overlap checks to prevent double bookings.
- Automated Expiration: Uses Background Services (Hosted Services) to automatically expire stale booking requests and keep availability accurate.
- Real-Time Notifications: Uses SignalR to send instant updates to React clients when booking statuses or disputes change.
- Online Payments: Integrated with the Paymob payment gateway to handle booking payments securely.
- Dispute Resolution: Includes a dispute management workflow with full audit trails.
- Security and Access Control: Implements ASP.NET Core Identity, JWT authentication, Role-Based Access Control (RBAC), and OTP verification.
- Performance Optimization: Uses In-Memory Caching and AutoMapper to improve API response times.

## Architecture and Design Patterns

The backend exposes over 40 RESTful APIs built with Clean Architecture to maintain a clear separation of concerns and make the codebase easy to scale and test.

- Clean Architecture: Separates domain entities, business logic, data access, and API endpoints into independent layers.
- Repository Pattern and Unit of Work: Centralizes data access logic and manages database transactions cleanly.
- Specification Pattern: Encapsulates complex filtering, sorting, and pagination queries without code duplication.
- Multi-Tenant Backend: Structured to handle multiple user roles and isolated workflows safely.

## Tech Stack

- Backend: C#, .NET 10, ASP.NET Core Web API, Entity Framework Core, LINQ
- Frontend: React.js
- Database: MS SQL Server
- Real-Time: SignalR
- Caching and Mapping: In-Memory Caching, AutoMapper
- Security: ASP.NET Core Identity, JWT, RBAC, OTP
- Payment Gateway: Paymob

## Getting Started

### Prerequisites

- .NET 10 SDK
- MS SQL Server
- Visual Studio or VS Code

### Setup Steps

1. Clone the repository:
   git clone https://github.com/SobihMohamed/Makanak.git

2. Update configuration:
   Add your local SQL Server connection string, JWT secret key, and Paymob credentials in appsettings.json.

3. Apply database migrations:
   dotnet ef database update

4. Run the project:
   dotnet run

5. Open Swagger in your browser to view and test the available API endpoints.

## Author

Sobieh Mohamed
Backend .NET Developer | Full-Stack Software Engineer
GitHub: https://github.com/SobihMohamed
