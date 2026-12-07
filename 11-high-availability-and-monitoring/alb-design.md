# 🌐 Application Load Balancer (ALB) Architecture Design

![AWS](https://shields.io)
![Status](https://shields.io)
![Security](https://shields.io)

> **Objective:** Design a highly available, internet-facing **Application Load Balancer (ALB)** that securely terminates TLS traffic and distributes requests across two EC2 application servers deployed in isolated private subnets across separate Availability Zones.

---

## 🗺️ Architecture & Traffic Flow

```mermaid
flowchart TD
    Internet(("🌍 Internet"))
    
    subgraph PublicLayer["Public Subnets - Multi-AZ"]
        ALB["⚖️ Application Load Balancer<br/>Listeners: HTTP 80 ➔ HTTPS 443<br/>SSL: AWS ACM Certificate"]
    end

    TG["🎯 Target Group<br/>Protocol: HTTP :8080 | Health Check: /health"]

    subgraph AZ1["Availability Zone A"]
        subgraph PrivSubA["Private Subnet A"]
            EC2A["🖥️ EC2 App-A<br/>Port: TCP 8080"]
        end
    end

    subgraph AZ2["Availability Zone B"]
        subgraph PrivSubB["Private Subnet B"]
            EC2B["🖥️ EC2 App-B<br/>Port: TCP 8080"]
        end
    end

    Internet -->|"HTTPS :443 / HTTP :80"| ALB
    ALB --> TG
    TG -->|"TCP :8080"| EC2A
    TG -->|"TCP :8080"| EC2B
```

### Step-by-Step Request Lifecycle
1. **Client Request**: External users connect from the **Internet** via `HTTP (Port 80)` or `HTTPS (Port 443)`.
2. **TLS Termination & Redirect**: The **ALB** automatically redirects `HTTP :80` requests to `HTTPS :443` and decrypts traffic using an **AWS Certificate Manager (ACM)** certificate.
3. **Target Routing**: The ALB forwards decrypted requests to the registered **Target Group**.
4. **Backend Processing**: Traffic is balanced across **EC2 App-A** and **EC2 App-B** over `TCP 8080` inside isolated private subnets.

---

## ⚙️ Infrastructure Specifications

| Component | Configuration | Details & Purpose |
| :--- | :--- | :--- |
| **Load Balancer** | Internet-Facing ALB | Deployed across **Public Subnet A** and **Public Subnet B**. |
| **Listeners** | `HTTPS :443` & `HTTP :80` | `Port 80` enforces `301` redirect to `Port 443` (secured via **ACM**). |
| **Target Group** | Instance Target Type | Routes traffic to backend instances on `TCP 8080`. |
| **Health Checks** | `HTTP GET /health` | Monitors instance availability on `Port 8080` before routing traffic. |
| **Compute** | `EC2 App-A` & `EC2 App-B` | Hosted in **Private Subnet A** and **Private Subnet B** across two AZs. |

---

## 🛡️ Security & High Availability

### Defense-in-Depth Security
* **Edge Ingress Control**: The **ALB Security Group** accepts inbound `HTTPS (443)` and `HTTP (80)` traffic from `0.0.0.0/0` (the internet).
* **Strict Backend Isolation**: The **Application Security Group** only permits inbound `TCP 8080` traffic originating directly from the **ALB Security Group ID**.
* **Zero Direct Public Exposure**: Both EC2 instances reside in **Private Subnets** with no public IP addresses assigned.
* **Restricted Administration**: Administrative access (e.g., SSH/SSM) is locked down and inaccessible from the public internet.

### Fault Tolerance & Availability
* **Multi-AZ Resilience**: Spanning two public and two private subnets across separate Availability Zones eliminates single points of failure.
* **Automated Failover**: Continuous health checks on `/health` ensure traffic is automatically drained from any unhealthy EC2 instance and routed exclusively to healthy targets.

---

> [!NOTE]
> **Project Scope & Limitations**  
> This repository serves as a cloud architecture design exercise. No live AWS infrastructure (ALB, VPC, or EC2 instances) was provisioned or billed during this project.
