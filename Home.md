Multi-Tenant Architecture in ASP.NET Core
This setup enables an ASP.NET Core application to support multiple tenants, each with its own database, while sharing a common authentication system.

How It Works
Shared Authentication Database

Stores user credentials and tenant details.
Each user is linked to a specific tenant.
Dynamic Tenant Database

Each tenant has its own separate database.
The system dynamically switches to the correct database based on the logged-in user.
Middleware for Tenant Resolution

Extracts tenant information (ID, name, connection string) from user claims.
Saves tenant details in the request context for use throughout the application.
Authentication & Authorization

Uses cookie-based authentication to keep users logged in.
Each user’s claims include their assigned Tenant ID and Connection String.
Database Context Factory

Creates the correct database context dynamically for each request.
Ensures that queries and updates happen in the right tenant’s database.
Automated Database Migrations

A migration tool (I created Console Application to handle migrations) updates all tenant databases when changes occur.
Ensures schema consistency across all tenants.