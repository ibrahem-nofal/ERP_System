# ERP System

An Arabic-first, RTL enterprise resource planning (ERP) web application built with **ASP.NET Core MVC (.NET 8)** and **Entity Framework Core 8** on **SQL Server**.

The system covers the day-to-day operations of a distribution or retail business: master data, multi-store inventory, purchasing, sales, customer and supplier payments, double-entry accounting, operational reports and application settings. It is a server-rendered MVC application with a service layer, cookie-based authentication and Razor views.

---

## Table of Contents

- [Overview](#overview)
- [Key Modules & Features](#key-modules--features)
- [Architecture & Design Patterns](#architecture--design-patterns)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Business Workflows](#business-workflows)
- [Known Limitations](#known-limitations)

---

## Overview

The application solves the core operational and financial workflows of a small-to-medium trading business:

- **Define once, reuse everywhere** — companies, stores, units, item categories, items, customers, suppliers, employees and delegates are maintained centrally before any transaction is recorded.
- **Buy and sell with full document flow** — purchase and sales invoices support line items, discounts, cash/credit terms, delivery dates and return references.
- **Keep stock accurate** — every purchase, sale and warehouse transfer updates per-store stock balances and writes an inventory transaction record.
- **Post accounting automatically** — confirming an invoice creates a balanced journal entry (including cost of goods sold on sales) against a hierarchical chart of accounts.
- **See the business at a glance** — a dashboard with KPIs, recent activity and a six-month sales/purchase trend, plus dedicated sales, purchasing and inventory reports with charts.
- **Configure without redeploying** — company profile, logo, financial defaults and inventory valuation method are stored as settings.

The UI is fully Arabic and right-to-left (`dir="rtl"`), using Bootstrap RTL and the Cairo font.

---

## Key Modules & Features

### Authentication & Accounts

| Feature | Implementation |
| --- | --- |
| Cookie authentication | `Microsoft.AspNetCore.Authentication.Cookies` configured in `Program.cs`, 60-minute expiry, login path `/Account/Login` |
| Registration | `AccountController.Register` (GET/POST) creates users in the `Logins` table with duplicate-username validation |
| Login / Logout | Credentials validated against `Logins`; claims identity signed in with `IsPersistent = true` |
| Route protection | `[Authorize]` applied to the operational controllers; default route is `Base/Index` |
| Login UI | Dedicated Arabic RTL login and registration screens |

### Dashboard

- KPI totals: total sales, total purchases, customer count and item count (`DashboardController`).
- Six-month monthly sales vs. purchases trend rendered with **Chart.js 4.4**.
- Latest five activity-log entries displayed as recent activity.

### Master Data (Define Modules)

| Module | Controller | Notes |
| --- | --- | --- |
| Company | `DefineCompanyController` | Company code, name, address, tax number, phones |
| Stores | `DefineStoreController` | Address, manager, multiple phones, images, email, opening hours, notes, active flag |
| Units | `DefineUnitController` | Unit of measure definitions |
| Item categories | `DefineCategoryController` | Category name and details |
| Items | `DefineItemController` | Buy/sell prices, multiple codes (`ItemCode`), images, categories, company, default store, unit, minimum quantities, fraction/discount flags |
| Customers | `DefineCustomerController` | Contact details, multiple phones, start/birth dates and customer-item associations |
| Suppliers | `DefineSupplierController` | Contact details and multiple phones |
| Employees | `DefineEmployeeController` | Role type, gender, address, national ID (unique), birth date, qualification, marital state, phones, photo |
| Delegate members | `DefineDelegateMemberController` | Links an employee to delegate/sales-representative role |
| Expense names | `DefineExpenseNameController` | Revenue/expense classification entries |
| Revenue names | `DefineRevenueNameController` | Revenue classification entries |

Define modules provide list and form screens, with details, edit and delete actions where applicable, and server-side validation via Data Annotations with Arabic validation messages.

### Inventory

- **Per-store stock balances** — composite-key `Inventory` entity (`StoreId` + `ItemId`) with `CurrentQuantity` and `LastUpdated`.
- **Immutable stock ledger** — `InventoryTransaction` records item, store, quantity, type (`Purchase`, `PurchaseReturn`, `Sale`, `SaleReturn`, `Adjustment`), reference document, assigned employee and remarks.
- **Stock movements** — `InventoryService.AddStockAsync` / `RemoveStockAsync` update balances and append transactions inside the same unit of work.
- **Inventory views** — `InventoryController` provides a stock list and a store/item drill-down, with a charted inventory report.

### Purchasing

- `InvoicePurchaseController` — list, create, details, edit and delete.
- Header/line-item model: `InvoicePurchaseHeader` + `InvoicePurchaseDetail`.
- Invoice types: `PurchaseCash`, `PurchaseCredit`, `PurchaseReturn`; order status `wait` / `recieved` / `returned` / `returning`; payment status `open` / `closed`.
- Line totals and net amounts are **computed columns** in SQL Server (`quantity * unitPrice`, `totalAmount - discount`).
- Posting a purchase increases stock through `InventoryService` and creates an automatic journal entry (Debit Inventory / Credit Cash or Accounts Payable).
- Purchase payments are recorded through `PurchasePaymentController`, which updates the invoice's `Paid`, `Remain` and `PayStatus`.

### Sales

- `InvoiceSaleController` — list, create, details, edit and delete.
- Header/line-item model: `InvoiceSaleHeader` + `InvoiceSaleDetail`, with customer, delegate, store and assigned employee relations.
- Invoice types: `SalesCash`, `SalesCredit`, `SalesReturnCash`, `SalesReturnCredit`; order status `wait` / `sent` / `returned` / `returning`.
- Cash vs. credit is derived from the payment status on creation (`SalesCash` / `SalesCredit`).
- Posting a sale removes stock and generates a balanced journal entry including **COGS** (Debit Cash/Receivables and COGS, Credit Sales and Inventory).
- Sale payments are recorded through `SalePaymentController`, updating invoice balances and closing fully paid invoices.

### Inventory Transfers

- `InventoryTransferController` — list, create, edit, details and delete.
- `InvoiceTransferHeader` / `InvoiceTransferDetail` capture source store, destination store, date, assigned employee, remarks and moved item quantities.

### Accounting

- **Hierarchical chart of accounts** (`ChartOfAccount`): unique account code, parent code, account type (`Asset`, `Liability`, `Equity`, `Revenue`, `Expense`), levels 1–5, leaf flag, normal balance (`Debit`/`Credit`) and notes.
- **Journal entries** (`JournalEntry` + `JournalDetail`): description, source type, optional purchase/sales invoice links, assigned employee, debit/credit lines.
- `JournalEntryController` supports listing, entry creation with debit/credit balance validation, and a details view.
- `JournalEntryService` can resolve or auto-create standard accounts (`1100` cash, `1101` receivables, `1200` inventory, `2100` payables, `4100` sales, `5100` COGS) and persist automatic entries.

### Reports

`ReportsController` + `ReportService` provide:

- **Sales report** — total sales, invoice count, new customers, average invoice value, month-over-month comparison, six-month series and top-selling items.
- **Purchases report** — total purchases, invoice count, new suppliers, total payments, month-over-month comparison, six-month series and top suppliers.
- **Inventory report** — total inventory value, item count, low-stock count, today's movement count and stock grouped by category.

All three render Chart.js visualisations.

### Settings

`SettingsController` with three areas, persisted through the key/value `Setting` entity:

- **Company profile** — code, name, address, tax number, contact number and logo upload to `wwwroot/images`.
- **Financial** — currency, tax percentage, fiscal year start and automatic numbering flag.
- **Inventory** — stock valuation method (default `FIFO`), with units and categories loaded for reference.

### Activity Log

`ActivityLogController` lists the 100 most recent `ActivityLog` records (user, form, operation, company, timestamp and payload).

---

## Architecture & Design Patterns

The solution follows a **layered MVC architecture**:

```
HTTP request
   ↓
Controller (Controllers/*.cs)        ← routing, model binding, validation, TempData
   ↓
Service layer (Services/)            ← business rules, EF Core queries, stock & journal posting
   ↓
DbContext (Data/AppDbContext.cs)     ← entity configuration, constraints, relations
   ↓
SQL Server
   ↓
Razor view (Views/**/*.cshtml)       ← server-rendered Arabic RTL UI
```

**Patterns and practices actually used in the code:**

- **MVC** — thin-ish controllers, Razor views, strongly typed view models.
- **Service layer with interfaces** — `Services/Interfaces/I*Service.cs` and `Services/Implementations/*Service.cs` for company, store, unit, item, category, account, customer, supplier, employee, delegate, expense/revenue names, inventory, journal entries and reports.
- **Dependency injection** — all 15 services registered as scoped in `Program.cs` alongside `AppDbContext` and cookie authentication.
- **ViewModel pattern** — `ViewModels/` holds form/request models (`AddItemVm`, `AddEmpVm`, `AddStoreVm`, `CompanyProfileViewModel`, `FinancialSettingsViewModel`, `Reports*Vm`, etc.).
- **EF Core Fluent API configuration** — composite keys, unique indexes, computed columns, delete behaviors and check constraints in `AppDbContext.OnModelCreating`.
- **Data Annotations validation** — required fields, string lengths, ranges and compare rules, surfaced through `ModelState`.
- **Anti-forgery protection** — `[ValidateAntiForgeryToken]` on state-changing POST actions.
- **Automatic accounting integration** — invoice services call the journal-entry service rather than duplicating posting logic.
- **Automatic inventory integration** — invoice and transfer flows call the inventory service to keep balances and ledger in sync.

There is **no repository/unit-of-work abstraction** — services use `AppDbContext` directly. There is no CQRS, no MediatR, no AutoMapper, no background processing and no test project; the README intentionally documents only what exists.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | C# (nullable reference types + implicit usings enabled) |
| Runtime / framework | .NET 8 (`net8.0`), ASP.NET Core MVC |
| ORM | Entity Framework Core 8.0.22 (`Microsoft.EntityFrameworkCore`, `.SqlServer`, `.Tools`) |
| Database | Microsoft SQL Server (default `localhost\SQLEXPRESS`, database `SalesMVC`, Windows authentication) |
| Authentication | ASP.NET Core cookie authentication |
| UI | Razor views, HTML5, CSS3, Arabic RTL layout |
| CSS framework | Bootstrap 5.3 RTL (CDN) plus vendored Bootstrap assets in `wwwroot/lib` |
| Icons & fonts | Bootstrap Icons 1.10.5 (CDN), Google Fonts **Cairo** |
| Client scripting | jQuery 3.6 (CDN), Bootstrap bundle JS (CDN), vanilla JS for interactivity |
| Charts | Chart.js 4.4 (dashboard, CDN) and Chart.js (report pages, CDN) |
| Tooling | EF Core CLI migrations, Visual Studio 2022 solution (`ERP_System.sln`) |

No Docker, CI pipeline or automated test framework is present in the repository.

---

## Project Structure

```
aprove ERP_System/
├── ERP_System.sln
├── README.md
├── .gitignore
└── ERP_System/
    ├── Controllers/                 # 26 MVC controllers
    │   ├── AccountController.cs
    │   ├── BaseController.cs
    │   ├── DashboardController.cs
    │   ├── Define*.cs               # master data modules
    │   ├── InvoicePurchaseController.cs
    │   ├── InvoiceSaleController.cs
    │   ├── InventoryTransferController.cs
    │   ├── JournalEntryController.cs
    │   ├── ReportsController.cs
    │   └── SettingsController.cs
    ├── Data/
    │   └── AppDbContext.cs          # DbSets + Fluent API configuration
    ├── Migrations/                   # EF Core migrations and model snapshot
    ├── Models/                       # domain entities and auth models
    ├── ViewModels/                   # form, settings and report view models
    ├── Services/
    │   ├── Interfaces/               # I*Service contracts
    │   └── Implementations/          # EF Core backed services
    ├── Views/
    │   ├── Account/                  # Login, Register
    │   ├── Base/                     # authenticated landing page
    │   ├── Dashboard/                # KPIs and charts
    │   ├── Define*/                  # master data screens
    │   ├── InvoicePurchase/          # list, create, edit, details
    │   ├── InvoiceSale/
    │   ├── Inventory/                # stock list and details
    │   ├── InventoryTransfer/
    │   ├── JournalEntry/
    │   ├── ChartOfAccount/
    │   ├── Reports/                  # Sales, Purchases, Inventory
    │   ├── Settings/                 # CompanyProfile, Financial, Inventory
    │   └── Shared/_Layout.cshtml     # RTL shell, sidebar, toast notifications
    ├── wwwroot/
    │   ├── css/                      # site.css, layout.css, dashboard.css
    │   ├── js/
    │   ├── lib/                      # Bootstrap, jQuery, validation
    │   └── favicon.ico
    ├── Program.cs                    # DI, auth, middleware, routing
    ├── ERP_System.csproj
    ├── appsettings.json
    └── Properties/launchSettings.json
```

---

## Database Design

Schema is managed exclusively through EF Core migrations.

- **Composite keys** — `CompanyPhone`, `EmpPhone`, `CustomerPhone`, `SupplierPhone`, `ItemCategory`, `ItemCode`, `CustomerItem`, `Inventory`.
- **Computed columns** — invoice line `TotalPrice = quantity * unitPrice`; invoice header `NetAmount = totalAmount - discount`.
- **Unique indexes** — `Employee.IdNumber`, `ItemCode.ItemCodeValue`, `ChartOfAccount.Code`.
- **Check constraints** — invoice types, order/payment statuses, payment methods, inventory transaction types and chart-of-account type/level/normal balance.
- **Delete behavior** — most invoice, payment, inventory and accounting relationships use `Restrict`; journal details and transfer details use `Cascade`.
- **Self-referencing hierarchy** — `ChartOfAccount.ParentCode → ChartOfAccount.Code` for the account tree.

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server (Express/LocalDB/Developer) reachable from your machine
- EF Core CLI tool (only needed for migrations):

```powershell
dotnet tool install --global dotnet-ef
```

### 1. Restore dependencies

From the repository root:

```powershell
dotnet restore ERP_System.sln
```

### 2. Configure the database connection

Edit `ERP_System/appsettings.json` and point `ConnectionStrings:DefaultConnection` at your SQL Server instance:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=SalesMVC;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

You can also override it without editing the file:

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=.\SQLEXPRESS;Database=SalesMVC;Trusted_Connection=True;TrustServerCertificate=True;"
```

### 3. Apply migrations

```powershell
dotnet ef database update --project ERP_System/ERP_System.csproj
```

This creates the `SalesMVC` database and all tables. To add a new migration later:

```powershell
dotnet ef migrations add <MigrationName> --project ERP_System/ERP_System.csproj
```

### 4. Run the application

```powershell
dotnet run --project ERP_System/ERP_System.csproj
```

The default `http` launch profile serves the app at **http://localhost:5017**. You can also open `ERP_System.sln` in Visual Studio 2022 and press **F5**.

### 5. Create the first account

The application does **not** seed any users. Because the default route (`Base/Index`) requires authentication, you will be redirected to the login page:

1. Open `/Account/Register`.
2. Create a username and password.
3. Sign in at `/Account/Login`.

---

## Configuration

| Setting | Location | Purpose |
| --- | --- | --- |
| `ConnectionStrings:DefaultConnection` | `appsettings.json` / environment variable | SQL Server database |
| `ASPNETCORE_ENVIRONMENT` | `launchSettings.json` | `Development` by default |
| Application URL | `Properties/launchSettings.json` | `http://localhost:5017` (or IIS Express `http://localhost:54396`) |
| Cookie login path / expiry | `Program.cs` | `/Account/Login`, 60 minutes |
| Company, financial and inventory settings | In-app `Settings` screens | Persisted in the `Settings` table |

---

## Business Workflows

**Purchase → stock in → accounting**

1. Create a purchase invoice for a supplier and store with line items.
2. On submit, stock is increased via `InventoryService` and an `InventoryTransaction` is written.
3. A journal entry is posted: Debit Inventory, Credit Cash (paid) or Accounts Payable (credit).
4. Record supplier payments; the invoice `Paid`, `Remain` and `PayStatus` are recalculated.

**Sale → stock out → accounting**

1. Create a sales invoice for a customer, store and delegate with line items.
2. Stock is decreased and a sales transaction is recorded.
3. A journal entry is posted including COGS: Debit Cash/Receivables and COGS, Credit Sales and Inventory.
4. Record customer payments; fully paid invoices are closed automatically.

**Store-to-store transfer**

1. Create an inventory transfer from a source store to a destination store.
2. Add the items and quantities to move and save the document.
3. Review the transfer from the list or details screen.

---

## Known Limitations

These are documented for transparency and match the current code:

- Passwords are stored and compared as plain text in the `Logins` table; hashing should be added before production use.
- Authorization is authentication-only (`[Authorize]`); no role/permission policies are enforced.
- The activity log is read-only — records are displayed but not written automatically by controllers.
- No automated tests, CI workflow, Dockerfile or caching layer are included.
- UI labels and some inline comments are Arabic; encoding of a few legacy comments may appear garbled.

---

*Built with ASP.NET Core MVC and Entity Framework Core on SQL Server.*
