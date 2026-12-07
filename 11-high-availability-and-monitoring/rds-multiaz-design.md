# 🗄️ Amazon RDS Multi-AZ Architecture

`AWS` • `PostgreSQL` • `Multi-AZ` • `TCP :5432` • `Proposed Architecture`

> **Objective:** Design a private **PostgreSQL** database architecture using a traditional **Amazon RDS Multi-AZ** deployment for automated failover and high availability.

---

## 🗺️ Architecture & Failover Flow

```mermaid
flowchart LR
    subgraph AppTier["Private App Subnets"]
        App["🖥️ Application Servers<br/>App Security Group"]
    end

    subgraph DBGroup["DB Subnet Group (Multi-AZ)"]
        subgraph AZA["AZ-A (Private DB-A)"]
            Primary[("🗄️ RDS Primary (PostgreSQL)<br/>TCP :5432 | Encrypted<br/>7-Day Automated Backups")]
        end

        subgraph AZB["AZ-B (Private DB-B)"]
            Standby[("🔄 RDS Standby (Passive)<br/>Synchronous Replication<br/>No Read Traffic")]
        end
    end

    App -->|"TCP :5432<br/>(RDS Endpoint)"| Primary
    Primary -.->|"Synchronous<br/>Replication"| Standby
```

---

## ⚙️ Specifications, Security & Availability

| Category | Configuration & Design |
| :--- | :--- |
| **Database Engine** | **Amazon RDS PostgreSQL** (`TCP 5432`) deployed across a **DB Subnet Group** spanning two AZs (**Private DB-A** & **Private DB-B**). |
| **High Availability** | Traditional **Multi-AZ** maintains a synchronous **Standby** in a separate AZ; upon failover, DNS updates the endpoint to the new primary (apps must handle reconnection). |
| **Security & Encryption** | **Not publicly accessible**; **DB Security Group** permits `TCP 5432` *only* from the **Application Security Group**; storage encryption enabled. |
| **Backup & Retention** | Automated backups enabled with a proposed **7-day retention** window. |

> [!IMPORTANT]
> **Multi-AZ vs. Read Replicas:** A traditional Multi-AZ standby instance is purely passive for failover and **cannot serve normal read traffic**.  
> **Limitation:** This is a proposed architecture; no live RDS instance was deployed or tested.
