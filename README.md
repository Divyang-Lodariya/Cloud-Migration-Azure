# Cloud Migration Strategies — Azure (CST8913)

> **Course:** CST8913 — Cloud Migration | Algonquin College, Ottawa  
> **Author:** Divyang Lodariya  
> **Video Walkthroughs:** [YouTube — @divyanglodariya](https://youtube.com/@divyanglodariya)

---

## Overview

This repository documents a series of progressive labs focused on **cloud migration strategies, IaaS/PaaS/SaaS architecture design, and multi-cloud service comparison** across AWS, Azure, and GCP.

The work follows real enterprise migration methodology — from discovery and assessment through architecture design, deployment planning, and cost analysis.

---

## Labs

### Lab 01 — Enterprise Migration Case Study: Royal Bank of Canada → Azure

**What this covers:**  
A detailed migration analysis for one of Canada's largest financial institutions. Covers migration drivers, infrastructure assessment questions, RACI matrix for stakeholder responsibilities, phased migration roadmap, and decision criteria.

**Key concepts applied:**
- Lift-and-shift (Rehost) vs. Refactor vs. Rearchitect strategy selection
- CapEx → OpEx cost model shift
- Compliance and security considerations for regulated industries
- Elastic scalability planning for peak banking traffic (payday, tax season)

**Migration Roadmap Designed:**

| Phase | Timeline | Scope |
|---|---|---|
| Planning & Assessment | Month 1 | Stakeholder RACI, infrastructure discovery, cost comparison |
| Design & Build | Months 2–3 | Azure VM setup, networking, NSG, storage |
| Migration & Testing | Months 3–7 | Rehost workloads, refactor to PaaS, UAT + security audit |
| Monitor & Optimize | Months 7–8 | Performance monitoring, cost validation |

---

### Lab 02 — IaaS Deployment: Flask + React + PostgreSQL on Azure VM

**What this covers:**  
Full 3-tier application deployment on Azure IaaS. Designed the architecture, provisioned the VM, installed and configured the full stack manually on Ubuntu.

**Architecture:**

```
User Browser
    │ HTTPS
    ▼
Azure Load Balancer
    │
    ▼
Network Security Group (Firewall — port control)
    │
    ├──▶ Azure VM (Ubuntu)
    │       ├── React Frontend (Nginx)
    │       └── Flask Backend (Python API)
    │
    └──▶ PostgreSQL Database (installed on VM)
            └── Azure Managed Disk (storage)
```

**Azure resources provisioned:**
- Azure Virtual Machine (Ubuntu LTS)
- Virtual Network (VNet) — private isolated network
- Network Security Group (NSG) — port-level traffic control
- Azure Managed Disk — persistent storage
- Azure Load Balancer — traffic distribution

**Why IaaS here?**  
IaaS gives full OS-level control needed when you can't use managed services — legacy app compatibility, custom runtime configurations, or compliance requirements that restrict PaaS usage.

---

### Lab 03 — PaaS Deployment: Same App on Azure App Service

**What this covers:**  
Redeployed the same Flask + React + PostgreSQL application using Azure PaaS services, then compared the operational difference vs. IaaS from Lab 02.

**PaaS resources used:**
- Azure App Service (Flask backend)
- Azure Database for PostgreSQL (Flexible Server)
- Azure Static Web Apps (React frontend)

**IaaS vs PaaS Comparison:**

| Dimension | IaaS (Lab 02) | PaaS (Lab 03) |
|---|---|---|
| OS management | Manual (you patch it) | Managed by Azure |
| Scaling | Manual configuration | Auto-scale built-in |
| Setup time | High | Low |
| Cost model | Pay for VM uptime | Pay for usage |
| Control | Full | Limited to app layer |
| Best for | Legacy apps, custom runtimes | Modern web apps, speed of delivery |

---

### Lab 04 — Migration Discovery & Assessment

**What this covers:**  
Infrastructure discovery and assessment methodology for migration planning. Covers how to inventory existing workloads, assess migration complexity, and recommend appropriate migration strategies per workload type.

**Concepts covered:**
- Migration assessment frameworks (Azure Migrate)
- Workload classification: migrate / modernize / retire / replace
- TCO (Total Cost of Ownership) analysis
- Dependency mapping

---

### Lab 06 — Multi-Cloud Service Comparison: AWS vs Azure vs GCP

**What this covers:**  
Side-by-side comparison of 30 cloud services across all three major providers. Designed as a reference for cloud-agnostic architecture decisions.

**Sample Mappings:**

| Category | AWS | Azure | GCP |
|---|---|---|---|
| Virtual Machines | EC2 | Virtual Machines | Compute Engine |
| Object Storage | S3 | Blob Storage | Cloud Storage |
| Serverless Compute | Lambda | Functions | Cloud Functions |
| Managed Kubernetes | EKS | AKS | GKE |
| NoSQL Database | DynamoDB | Cosmos DB | Firestore |
| CI/CD | CodePipeline | DevOps Pipelines | Cloud Build |
| Infrastructure as Code | CloudFormation | ARM Templates | Deployment Manager |
| ML / AI Platform | SageMaker | Machine Learning | Vertex AI |

**Key Insight:**  
All three providers offer equivalent core services. The differentiator is ecosystem fit — Azure integrates tightly with Microsoft enterprise tools, AWS has the broadest service depth, and GCP leads in data analytics (BigQuery) and AI/ML (Vertex AI).

---

## Skills Demonstrated

- Cloud migration strategy (Rehost, Replatform, Refactor, Rearchitect)
- IaaS architecture design and manual VM provisioning on Azure
- PaaS deployment using Azure App Service and managed databases
- Multi-cloud service mapping (AWS / Azure / GCP)
- Infrastructure cost analysis (CapEx vs OpEx)
- Enterprise stakeholder planning (RACI matrices)
- Network security design (VNets, NSGs, Load Balancers)

---

## Technologies

`Microsoft Azure` `AWS` `GCP` `Ubuntu Linux` `Flask (Python)` `React` `PostgreSQL` `Nginx` `Azure App Service` `Azure VM` `NSG` `VNet` `Azure Load Balancer`

---

## Author

**Divyang Lodariya**  
Cloud Development & Operations — Algonquin College, Ottawa  
[LinkedIn](https://linkedin.com/in/divyang-lodariya) | [YouTube](https://youtube.com/@divyanglodariya) | [GitHub](https://github.com/Divyang-Lodariya)
