# aws-ec2-alb-https-certificate

GitHub-ready documentation for configuring HTTPS on an EC2-backed Application Load Balancer (ALB) using AWS Certificate Manager (ACM).

> This repo contains step-by-step instructions with inline screenshots (embedded) and short explanations. Images are stored in `docs/images/` and referenced directly from the markdown so they render on GitHub.

---

## Quick visual walkthrough 🚀

### 1) ACM Dashboard — request certificate
![ACM Dashboard](docs/images/01-acm-dashboard.png)
> Open AWS Certificate Manager (ACM) and click **Request a certificate**. 🔒

### 2) Request public certificate — enter domain
![Request certificate](docs/images/02-acm-request-certificate.png)
> Add your domain name and choose **DNS validation** (recommended). 🧾

### 3) Domain validation — CNAME record shown
![Domain validation CNAME](docs/images/03-acm-domain-validation.png)
> ACM provides a CNAME record (Name + Value). Add this to your DNS provider or use Route 53. 🌐

### 4) Route53: no hosted zone example
![Route53 no matches](docs/images/05-route53-no-matches.png)
> If your domain isn't in Route 53, ACM can't create the record automatically — you'll add the CNAME at your DNS provider. ⚠️

---

## Architecture (Mermaid)

```mermaid
flowchart TD
    Client[Client (Browser)] -->|HTTPS (443)| ALB[Application Load Balancer (ALB)]
    ALB -->|HTTP (80) / HTTPS (443)| TG[Target Group]
    TG --> EC2[EC2 Instance(s)]

```

---

For full step-by-step instructions with embedded screenshots, see `docs/step-by-step-guide.md`.
