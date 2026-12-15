# ITI.FinalProject.WebAPI

An ASP.NET Core Web API for managing shipping orders, merchants, delivery representatives, branches, and the supporting location and pricing data. It includes order lifecycle management, configurable shipping fees, role-based CRUD permissions, and a SQL Server-backed Identity system.

## Features

- Create and track orders with customer, merchant, location, delivery, payment, product, and status information.
- Calculate shipping costs from the delivery method, city rates, merchant-specific rates, shipping speed, order weight, and village delivery.
- Manage merchants, employees, representatives, branches, governorates, cities, products, and shipping settings.
- Assign representatives to governorates and configure merchant-specific city shipping packages.
- Paginate and filter orders and administrative lists.
- Authenticate users with ASP.NET Core Identity and issue JWT bearer tokens.
- Configure per-role create, read, update, and delete powers for application resources.
- Explore the API through Swagger UI.

## Technology

- .NET 8 / ASP.NET Core Web API
- Entity Framework Core 8 with SQL Server
- ASP.NET Core Identity and JWT bearer authentication
- AutoMapper
- Swagger / Swashbuckle

## Solution structure

| Project | Responsibility |
| --- | --- |
| `ITI.FinalProject.WebAPI` | Application entry point, HTTP controllers, JWT/Swagger/CORS middleware, and startup seeding |
| `Application` | Application services, DTOs, interfaces, dependency registration, and AutoMapper profiles |
| `Domain` | Business entities, enums, and domain-level dependency registration |
| `Infrastructure` | EF Core `ShippingContext`, SQL Server setup, Identity persistence, repositories, unit of work, and migrations |

The application layer depends on the domain; infrastructure implements persistence for the application and domain; the API composes the layers at startup. Repository and service interfaces are used to separate controllers from data access.

## Requirements

- .NET 8 SDK
- SQL Server accessible to the application
- EF Core command-line tools (`dotnet-ef` 8.x) to apply migrations, if not already installed

## Configure and run

1. Configure the `con` SQL Server connection string and the JWT signing key (`SKey`). The checked-in `appsettings.json` contains a local SQL Server connection string and a placeholder signing key. Override these for your environment; do not use the checked-in key in a deployed environment.

   For local development, use User Secrets:

   ```powershell
   dotnet user-secrets init --project ITI.FinalProject.WebAPI\ITI.FinalProject.WebAPI.csproj
   dotnet user-secrets set "ConnectionStrings:con" "<your SQL Server connection string>" --project ITI.FinalProject.WebAPI\ITI.FinalProject.WebAPI.csproj
   dotnet user-secrets set "SKey" "<a long, random signing key>" --project ITI.FinalProject.WebAPI\ITI.FinalProject.WebAPI.csproj
   ```

   Alternatively, set the environment variables `ConnectionStrings__con` and `SKey`.

2. Restore the solution:

   ```powershell
   dotnet restore ITI.FinalProject.WebAPI.sln
   ```

3. Apply the existing Entity Framework migrations. Database migrations are **not** applied automatically at startup:

   ```powershell
   dotnet ef database update --project Infrastructure\Infrastructure.csproj --startup-project ITI.FinalProject.WebAPI\ITI.FinalProject.WebAPI.csproj
   ```

   If `dotnet ef` is unavailable, install a compatible EF Core CLI tool (8.x) before running the command.

4. Start the API:

   ```powershell
   dotnet run --project ITI.FinalProject.WebAPI\ITI.FinalProject.WebAPI.csproj
   ```

With the included launch profiles, the API listens on `http://localhost:5241` and `https://localhost:7057`. Swagger UI is available at `/swagger`.

## Startup data

On startup, the application ensures the `Admin`, `Merchant`, and `Representative` Identity roles exist, creates an `admin` account if one is missing, assigns that account to the `Admin` role, and inserts default shipping settings if the settings table is empty. The bootstrap admin password is currently hard-coded in `ITI.FinalProject.WebAPI\Program.cs`; replace this bootstrap credential mechanism before deploying the application. Startup does not create or migrate the database.

The initial settings are: base weight `50`, additional fee per kg `10`, ordinary shipping `70`, 24-hour shipping `100`, 15-day shipping `40`, and village delivery `25`. These values are inserted only when no settings exist and can subsequently be managed through the Settings API.

## Authentication and permissions

Sign in with `POST /api/login`, supplying an email address or username and password. A successful response contains a JWT in the `token` property. Send it on API requests as:

```http
Authorization: Bearer <token>
```

Example request:

```http
POST http://localhost:5241/api/login
Content-Type: application/json

{
  "emailOrUserName": "your-user-name",
  "password": "your-password"
}
```

Controllers perform role and permission checks for their operations. Admin access bypasses most CRUD permission checks; other roles can be configured with create/read/update/delete powers through the Role Powers API. The project configures JWT authentication but does not define a global `[Authorize]` policy, so authorization behavior is implemented by individual controller actions and is not uniform across every route. Review these checks before exposing the API publicly.

JWT signing uses the `SKey` configuration value. Issuer and audience validation are disabled in the current token-validation configuration.

## API reference

All routes below are relative to the API host. Unless noted otherwise, list endpoints use `GET`, creation uses `POST`, updates use `PUT`, and deletion uses `DELETE`. Individual controllers may return different success and error status codes. Swagger provides the generated request and response schemas.

| Resource | Routes |
| --- | --- |
| Authentication | `POST /api/login`; `GET /api/logout?UserId={userId}` |
| Orders | `GET /api/Orders`; `GET /api/Orders/{id}`; `POST /api/Orders`; `PUT /api/Orders/{id}`; `DELETE /api/Orders/{id}` |
| Order pages | `GET /api/OrderPage?pageNumber=1&pageSize=10` with optional `orderStatus`, `startDate`, and `endDate` |
| Representative orders | `GET /api/RepresentativeOrderPage/{representativeId}?pageNumber=1&pageSize=10` with optional `orderStatus`; `PUT /api/RepresentativeOrder/{id}` |
| Products | `GET /api/Products`; `GET /api/Products/{id}`; `POST /api/Products`; `PUT /api/Products/{id}`; `DELETE /api/Products/{id}` |
| Merchants | `GET /api/Merchant`; `GET /api/Merchant/{id}`; `POST /api/Merchant`; `PUT /api/Merchant/{MerchantId}`; `DELETE /api/Merchant/{MerchantId}`; `GET /api/MerchantPage?pageNumber=1&pageSize=10&name=` |
| Representatives | `GET /api/Representative`; `GET /api/Representative/{id}`; `POST /api/Representative`; `PUT /api/Representative/{id}`; `DELETE /api/Representative/{id}`; `GET /api/RepresentativePage?pageNumber=1&pageSize=10&name=`; `GET /api/representativeOptions` |
| Employees | `GET /api/Employees`; `GET /api/Employees/{id}`; `POST /api/Employees`; `PUT /api/Employees/{id}`; `DELETE /api/Employees/{id}`; `GET /api/EmployeePage?pageNumber=1&pageSize=10&name=` |
| Branches | `GET /api/Branches`; `GET /api/Branches/{id}`; `POST /api/Branches`; `PUT /api/Branches/{id}`; `DELETE /api/Branches?id={id}`; `GET /api/BranchPage?pageNumber=1&pageSize=10&name=`; `GET /api/branchOptions` |
| Cities | `GET /api/Cities`; `GET /api/Cities/{id}`; `POST /api/Cities`; `PUT /api/Cities/{id}`; `DELETE /api/Cities?id={id}`; `GET /api/CityPage?pageNumber=1&pageSize=10&name=`; `GET /api/cityOptions` |
| Governorates | `GET /api/Governorate`; `GET /api/Governorate/{id}`; `POST /api/Governorate`; `PUT /api/Governorate/{id}`; `DELETE /api/Governorate/{id}`; `GET /api/GovernoratePage?pageNumber=1&pageSize=10&name=`; `GET /api/governorateOptions` |
| Settings | `GET /api/Settings`; `GET /api/Settings/{id}`; `POST /api/Settings`; `PUT /api/Settings/{id}`; `DELETE /api/Settings/{id}` |
| Role powers | `GET /api/RolePowers`; `GET /api/RolePowers/{id}`; `POST /api/RolePowers`; `PUT /api/RolePowers/{id}`; `DELETE /api/RolePowers/{id}`; `GET /api/RolePowerPage?pageNumber=1&pageSize=10&name=`; `GET /api/roleOptions` |

Paged responses use `totalCount`, `totalPages`, and `list`. The usual page defaults are `pageNumber=1` and `pageSize=10`.

### Order and shipping behavior

An order includes customer contact and address data, its merchant and destination, optional representative, payment and delivery types, status, and a list of products. Creating an order calculates its shipping cost and records its creation time. The shipping calculation:

1. Uses the merchant's special city package for branch delivery when configured; otherwise uses the city's normal shipping rate.
2. Uses the merchant's special pickup rate for home delivery when configured; otherwise uses the city's pickup shipping rate.
3. Adds the configured charge for ordinary, 24-hour, or 15-day shipping.
4. Adds the per-kilogram fee for weight above the configured base weight, and adds the village fee when village delivery is selected.

The representative order update route supports delivery status and collection/notes updates. Order responses also include calculated company-profit information for applicable delivery and rejection statuses.

### Enum values

The API uses numeric JSON values for enums (no string-enum JSON converter is configured). Current enum mappings are:

| Enum | Values |
| --- | --- |
| `OrderStatus` | `0 New`, `1 Pending`, `2 RepresentativeDelivered`, `3 Delivered`, `4 Unreachable`, `5 Delayed`, `6 PartiallyDelivered`, `7 Cancelled`, `8 RejectedWithPayment`, `9 RejectedWithPartiallyPayment`, `10 RejectedWithoutPayment` |
| `OrderTypes` | `0 BranchDelivery`, `1 HomeDelivery` |
| `ShippingTypes` | `0 Ordinary`, `1 Within24Hours`, `2 Within15Days` |
| `PaymentTypes` | `0 Prepaid`, `1 CashOnDelivery`, `2 CreditCard` |

## Data model

`ShippingContext` extends the ASP.NET Core Identity database context and stores:

- **Users and access:** Identity users and roles, employee, merchant, and representative profiles, plus per-role CRUD powers by resource.
- **Locations:** Governorates, cities, branches, and the representative-to-governorate association.
- **Shipping operations:** Orders and their products, linked to merchants, destinations, branches, and optionally representatives.
- **Pricing:** Global shipping settings and merchant-specific special shipping packages.

Entity Framework migrations are in `Infrastructure\Migrations`. The EF model defines composite keys for role powers, representative/governorate assignments, and merchant/city special packages, and configures related foreign-key delete behavior.

## Testing

There is currently no test project in the solution.
