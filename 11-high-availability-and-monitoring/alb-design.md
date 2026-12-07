# 🌐 Application Load Balancer (ALB) Architecture Design

`AWS` • `Multi-AZ` • `HTTPS :443` • `Design Exercise`

> **Objective:** Design a highly available, internet-facing **Application Load Balancer (ALB)** that terminates TLS traffic and balances requests across two EC2 instances in isolated private subnets across separate Availability Zones.

---

## 🗺️ Architecture & Traffic Flow

```mermaid
flowchart LR
    Internet(("🌍 Internet")) -->|"HTTPS :443<br/>(HTTP :80 ➔ 443)"| ALB

    subgraph Public["Public Subnets (Multi-AZ)"]
        ALB["⚖️ Application Load Balancer<br/>ACM SSL Certificate"]
    end

    ALB --> TG["🎯 Target Group<br/>HTTP :8080 | /health"]

    subgraph AZ_A["AZ-A (Private Subnet A)"]
        EC2A["🖥️ EC2 App-A<br/>TCP :8080"]
    end

    subgraph AZ_B["AZ-B (Private Subnet B)"]
        EC2B["🖥️ EC2 App-B<br/>TCP :8080"]
    end

    TG --> EC2A
    TG --> EC2B
```

---

## ⚙️ Specifications & Security Overview

| Category | Configuration & Design |
| :--- | :--- |
| **Load Balancer** | Internet-facing ALB across **Public Subnet A & B** with **ACM** SSL certificate (`HTTP :80` redirects to `HTTPS :443`). |
| **Target & Health** | Routes to EC2 instances on **TCP 8080**; monitors availability via **`/health`** check path. |
| **Security Groups** | **ALB SG:** Allows `80/443` from `0.0.0.0/0` • **App SG:** Allows `TCP 8080` *only* from ALB SG. |
| **Isolation & HA** | EC2 instances sit in **Private Subnets A & B** (no public IPs, restricted admin access) across 2 AZs. |

> [!NOTE]
> **Limitation:** This is an architecture design exercise; no live AWS resources were deployed.
