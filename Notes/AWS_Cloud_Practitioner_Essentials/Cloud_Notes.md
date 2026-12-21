# AWS Cloud Practitioner Essentials — Study Notes

> **Course:** AWS Cloud Practitioner Essentials (AWS Skill Builder)  
> **Exam Alignment:** AWS Certified Cloud Practitioner (CLF-C02)  
> **Note Style:** Plain, easy-to-reread language. Any necessary technical terms include a simple explanation in parentheses `(...)`.

---

## Module 1: Cloud Concepts, Global Infrastructure & Shared Responsibility

### 1. Client-Server Model
- **What it is:** A basic computing setup where a **Client** (a user, browser, or app that asks for something) sends a request to a **Server** (a computer or service that processes the request and sends back a response).
- **Simple analogy:** Like a coffee shop—you (the client) place an order, and the barista (the server) makes the drink and hands it back.

---

### 2. Six Key Benefits of the AWS Cloud
1. **Trade upfront expense for variable expense:** Pay only for the computing resources you actually use, instead of buying expensive servers before you know your demand.
2. **Benefit from massive economies of scale:** Because AWS serves millions of customers, it buys hardware at huge scale and passes those lower prices to you.
3. **Stop guessing capacity:** Use **Scalability / Elasticity** (growing or shrinking resources automatically based on real-time traffic) so you never over-pay for idle servers or crash from too little capacity.
4. **Increase speed and agility:** Launch new servers and apps in minutes instead of weeks, helping you react faster to market changes.
5. **Stop spending money running and maintaining data centers:** Let AWS handle physical buildings, electricity, cooling, and hardware repairs so your team can focus on building products.
6. **Go global in minutes:** Deploy your application to customers around the world in minutes using AWS's existing global locations, lowering **Latency** (the delay between a user's action and the app's response).

---

### 3. AWS Global Infrastructure
- **AWS Region:** A physical geographic area around the world (like Ireland `eu-west-1` or Singapore) that contains multiple isolated groups of data centers.
- **Availability Zone (AZ):** One or more physical data centers inside a Region with independent power, networking, and connectivity. Every AWS Region has **at least 3** physically separate AZs.
- **High Availability:** Designing your system so it stays online and accessible even if something breaks (achieved by spreading your app across multiple AZs).
- **Fault Tolerance:** The ability of a system to keep working smoothly without interruption when a component (like an entire AZ) fails.

> **Exam Tip:** Always deploy across **multiple Availability Zones** for high availability and fault tolerance, and choose **Regions** close to your users to reduce latency.

---

### 4. AWS Shared Responsibility Model
Security on AWS is divided between AWS and the customer:

| Layer | Who is Responsible? | What It Covers |
| :--- | :--- | :--- |
| **Security *IN* the cloud** | **Customer** | Customer data, **Client-side encryption** (encrypting data before sending it to AWS), and controlling who has access to your data. |
| **Shared (Varies by service)** | **Customer or AWS** | **Server-side encryption** (encrypting data after it reaches AWS), network traffic protection, platform/app management, **OS** (Operating System) patching, and firewall rules. |
| **Security *OF* the cloud** | **AWS** | Physical data centers, hardware, **Hypervisor** (virtualization software that keeps different customers' workloads isolated), and global networking/compute/storage infrastructure. |

> **Exam Tip:** Remember the core rule: **AWS = Security OF the cloud** (physical & underlying infrastructure); **Customer = Security IN the cloud** (your data, access permissions, and OS/app configurations depending on the service).

---
