# aws-ec2-alb-https-certificate

GitHub-ready documentation for configuring HTTPS on an EC2-backed Application Load Balancer (ALB) using AWS Certificate Manager (ACM). This repo is *documentation-first* — steps are written and screenshots are referenced as placeholders so you can drop your screenshots into `docs/images/` and publish directly to GitHub.

## Repository structure

```
aws-ec2-alb-https-certificate/
├── README.md                  # Project overview + quick start + diagram
└── docs/
    ├── step-by-step-guide.md  # Full step-by-step guide with screenshots
    └── images/
        ├── 01-acm-dashboard.png
        ├── 02-acm-request-certificate.png
        ├── 03-acm-domain-validation.png
        ├── 04-acm-cname-record.png
        ├── 05-route53-no-matches.png
        ├── 06-lb-choose-type.png
        ├── 07-lb-basic-config.png
        ├── 08-lb-network-mapping.png
        ├── 09-lb-security-groups.png
        ├── 10-lb-listener-80.png
        ├── 11-tg-create.png
        ├── 12-tg-created.png
        ├── 13-lb-provisioning.png
        ├── 14-lb-add-https-listener.png
        ├── 15-listener-https-settings.png
        ├── 16-listener-forward-to-tg.png
        └── (add any extras you have)
```

> **Note:** Replace or add your actual screenshot filenames in `docs/images/` if they differ. The guide references these filenames in-order.

---

## Project name
**aws-ec2-alb-https-certificate**

## Summary
This repository documents how to provision an SSL/TLS certificate using AWS Certificate Manager (ACM), create an Application Load Balancer (ALB) that terminates HTTPS, and route traffic to EC2 targets. The documentation is written for a real-world setup but includes placeholders so you can publish the guide even if you don't have a real domain.

## Architecture (Mermaid)

```mermaid
flowchart TD
    Client[Client (Browser)] -->|HTTPS (443)| ALB[Application Load Balancer (ALB)]
    ALB -->|HTTP (80) / HTTPS (443)| TG[Target Group]
    TG --> EC2[EC2 Instance(s)]
```

The ALB terminates TLS (ACM certificate attached) and forwards traffic to the target group that contains EC2 instances.

## Quick Start

1. Open the AWS Console and request a **public** certificate in **ACM** (region: *us-east-1* for CloudFront; use your ALB region for load balancers).
2. Validate ownership using **DNS** validation (ACM will give you a CNAME record).
3. Create an **Application Load Balancer (ALB)** and a **Target Group** (type: Instances).
4. Add a listener for **HTTPS (443)** and choose the ACM certificate.
5. Point your DNS (A/ALIAS) to the ALB DNS name.

---
