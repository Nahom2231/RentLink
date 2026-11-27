# 🏠 RentLink — Property Lease & Tenancy Management System

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![Clean Architecture](https://img.shields.io/badge/Architecture-Clean%20%2F%20DDD-blue?style=for-the-badge)](https://blog.cleancoder.com/)
[![CI](https://github.com/Nahom2231/RentLink/actions/workflows/ci.yml/badge.svg)](https://github.com/Nahom2231/RentLink/actions)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

**RentLink** is an enterprise-grade property rental, lease lifecycle, and municipal tenancy regulatory platform designed with **ASP.NET Core** and **Clean Architecture (Domain-Driven Design)** principles. It streamlines communication and transactions among landlords, tenants, and municipal tenancy regulatory officers.

---

## 🌟 Core Features

- 🏢 **Property Lifecycle Management**
  - Granular property registration and state tracking: `Draft`, `Available`, `Rented`, and `UnderMaintenance`.
  - Detailed property profiling including amenities, unit dimensions, and tenancy rules.

- 📝 **Digital Lease Lifecycle & Signatures**
  - Multi-party digital agreement workflow: `PendingLandlordSignature` ➔ `PendingRenterSignature` ➔ `Active` ➔ `Terminated`.
  - Automated validity checks and lease duration enforcement.

- 🔍 **Condition Inspections**
  - Standardized inspection workflows for `MoveIn` and `MoveOut` phases.
  - Transparent documentation of property conditions to resolve deposit and maintenance disputes.

- 💳 **Payment & Financial Ledger**
  - Rent scheduling, payment processing, and transaction status verification (`Pending`, `Success`, `Failed`).
  - Auditable transaction records for rental accounting.

- 🛠️ **Maintenance & Ticketing Desk**
  - Centralized issue reporting with priority escalation: `Open` ➔ `InProgress` ➔ `Resolved` ➔ `Escalated`.
  - Direct communication channel between tenants and property maintenance teams.

- 🏛️ **Municipal Regulatory Oversight**
  - Dedicated role for `MunicipalityOfficer` to ensure legal tenancy compliance, dispute arbitration, and municipal housing standards.

---

## 🏛️ System Architecture

RentLink is built following **Clean Architecture** to ensure loose coupling, high testability, and clear separation of concerns:

```
RentLink/
├── RentLink.API/             # Presentation Layer: Controllers, Swagger, Dependency Injection
├── RentLink.Application/     # Application Layer: Business logic, Use cases, CQRS/DTOs
├── RentLink.Core/            # Domain Layer: Enterprise entities, Enums, Business rules
│   ├── Entities/             # Property, LeaseAgreement, PaymentRecord, MaintenanceTicket, etc.
│   └── Enums/                # UserRole, PropertyStatus, LeaseStatus, TicketStatus, etc.
└── RentLink.Infrastructure/  # Infrastructure: EF Core, Database contexts, External integrations
```

### 🔄 Domain Lifecycle & Architecture Workflow

```mermaid
flowchart TD
    subgraph Roles ["Key Stakeholders"]
        LL["Landlord"]
        RT["Renter (Tenant)"]
        MO["Municipality Officer"]
    end

    subgraph PropertyFlow ["Property Lifecycle"]
        P1["Draft Property"] --> P2["Available"]
        P2 --> P3["Rented"]
        P3 --> P4["Under Maintenance"]
        P4 --> P2
    end

    subgraph LeaseFlow ["Digital Lease State Machine"]
        L1["Pending Landlord Signature"] --> L2["Pending Renter Signature"]
        L2 --> L3["Active Lease"]
        L3 --> L4["Terminated"]
    end

    subgraph InspectionFlow ["Condition Audits"]
        I1["Move-In Inspection"] --> L3
        L3 --> I2["Move-Out Inspection"]
    end

    subgraph OperationsDesk ["Operations Desk"]
        PAY["Rent Payments (Pending / Success / Failed)"]
        TCK["Maintenance Tickets (Open / InProgress / Resolved / Escalated)"]
    end

    LL -->|Registers| P1
    LL -->|Initiates| L1
    RT -->|Signs| L2
    MO -->|Audits Compliance| L3
    RT -->|Submits| PAY
    RT -->|Logs Issue| TCK
```

### Domain Models
- **User / Renter / Landlord**: Role-based entity structure supporting Tenants, Landlords, and Municipal Officers.
- **Property**: Core unit representation and operational availability states.
- **LeaseAgreement**: Legal contract state machine binding renter, landlord, and unit terms.
- **PaymentRecord**: Financial transactions tracking rental dues and settlements.
- **MaintenanceTicket**: Incident lifecycle management.
- **ConditionInspection**: Photographic and textual condition checkpoints during occupancy changes.

---

## 🚀 Getting Started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) (version 8.0 or later)
- Relational Database (SQL Server / PostgreSQL)
- [Visual Studio 2022](https://visualstudio.microsoft.com/) or [VS Code](https://code.visualstudio.com/)

### Installation & Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Nahom2231/RentLink.git
   cd RentLink
   ```

2. **Restore dependencies:**
   ```bash
   dotnet restore
   ```

3. **Configure Database Connection:**
   Update the connection string in `RentLink.API/appsettings.json`:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=localhost;Database=RentLinkDb;Trusted_Connection=True;TrustServerCertificate=True;"
   }
   ```

4. **Apply EF Core Migrations:**
   ```bash
   dotnet ef database update --project RentLink.Infrastructure --startup-project RentLink.API
   ```

5. **Run the API:**
   ```bash
   dotnet run --project RentLink.API
   ```
   Explore endpoints via Swagger UI at `https://localhost:port/swagger`.

---

## 👨‍💻 Author

**Nahom** — Full-Stack Software Developer  
- GitHub: [@Nahom2231](https://github.com/Nahom2231)  
- Email: [nahom0462@gmail.com](mailto:nahom0462@gmail.com)
