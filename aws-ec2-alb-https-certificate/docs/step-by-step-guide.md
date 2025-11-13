# Step-by-step guide — EC2 + ALB + HTTPS (ACM)

## Purpose
Detailed step-by-step instructions with screenshot placeholders. The guide assumes you will fill-in or replace screenshots stored in `docs/images/`.

---

## Prerequisites
- AWS account with permissions to ACM, EC2, and Route 53 (or your DNS provider).
- At least one EC2 instance running a simple web server on port 80 (for target registration).
- (Optional) a domain name if you want a publicly trusted certificate. This guide also works as an architectural and operational doc if you don't have a domain — screenshots remain valid.

---

## Step 1 — Request a certificate in ACM

1. Open **AWS Certificate Manager (ACM)** in the AWS Console.
2. Click **Request a certificate** → **Request a public certificate**.
3. Enter your domain name (e.g. `example.com` or `*.example.com`) and select **DNS validation**.

**Screenshot:** `docs/images/01-acm-dashboard.png` and `docs/images/02-acm-request-certificate.png`.

4. ACM will display a **CNAME** validation record (Name + Value). Copy those values.

**Screenshot:** `docs/images/03-acm-domain-validation.png` and `docs/images/04-acm-cname-record.png`.

> If your domain is in Route 53 you can click **Create records in Route 53** and ACM will add the record automatically. If not, add the CNAME in your DNS provider.

**Screenshot (Route53 no-hosted-zone example):** `docs/images/05-route53-no-matches.png`.

---

## Step 2 — Create a Target Group

1. Open **EC2 → Target Groups → Create target group**.
2. Choose **Target type: Instances**, protocol **HTTP**, port **80**, and select your VPC.
3. Configure health check path `/` (or your app endpoint) and create the TG.

**Screenshots:** `docs/images/11-tg-create.png`, `docs/images/12-tg-created.png`.

---

## Step 3 — Create an Application Load Balancer (ALB)

1. Open **EC2 → Load Balancers → Create load balancer** and choose **Application Load Balancer**.

**Screenshot:** `docs/images/06-lb-choose-type.png`.

2. Basic configuration: choose a name, scheme `Internet-facing`, IP type `IPv4`.

**Screenshot:** `docs/images/07-lb-basic-config.png`.

3. Network mapping: pick the VPC and at least two public subnets in different AZs.

**Screenshot:** `docs/images/08-lb-network-mapping.png`.

4. Security groups: attach or create a security group that allows incoming **80** and **443**.

**Screenshot:** `docs/images/09-lb-security-groups.png`.

5. Listeners and routing: default listener **HTTP:80** forward to your target group (you will add HTTPS listener in the next step).

**Screenshot:** `docs/images/10-lb-listener-80.png`.

6. Review and create the load balancer. Wait a few minutes for provisioning.

**Screenshot (provisioning):** `docs/images/13-lb-provisioning.png`.

---

## Step 4 — Attach HTTPS listener and ACM certificate

1. In the ALB console open your load balancer → **Listeners** → **Add listener**.
2. Choose **Protocol: HTTPS**, **Port: 443**.
3. Under **Default SSL certificate**, choose the certificate from ACM (select the one you requested earlier). If certificate is still in `Pending validation`, you can continue and attach later once it becomes **Issued**.

**Screenshots:** `docs/images/14-lb-add-https-listener.png`, `docs/images/15-listener-https-settings.png`.

4. Default action: **Forward to target group** (select the TG you created).

**Screenshot:** `docs/images/16-listener-forward-to-tg.png`.

---

## Step 5 — DNS configuration (explanatory)

1. Once ALB is created, copy its **DNS name** (found on the ALB details page).
2. Create an **A (alias)** record in your DNS provider or Route 53 pointing your domain (`example.com`) to the ALB DNS name.

> If you used DNS validation earlier, ACM will issue the certificate when the CNAME validation record is visible from the public DNS.

---

## Step 6 — Verification

1. Browse to `https://your-domain.example` and verify the lock icon and certificate details.
2. If you don't have a domain, test using the ALB DNS name in a browser (HTTPS will only work if ACM certificate is issued and attached). If no certificate, you can still test HTTP over ALB: `http://ALB-DNS-Name`.

**Optional:** For local testing without a domain you can use a self-signed certificate installed on an EC2 instance and test direct HTTPS to that instance (not via ALB).

---

## Troubleshooting

- **ACM stays in Pending validation**: ensure the CNAME record (Name + Value) is added to the public DNS and the record is not blocked by the provider.
- **ALB returns 503**: check target group health checks and that instances are `Healthy`.
- **HTTPS handshake errors**: verify the ACM certificate is in the same region as the ALB and that the ALB listener has the certificate selected.

---

## How to publish this repo to GitHub (example commands)

```bash
# create repo locally
mkdir aws-ec2-alb-https-certificate
cd aws-ec2-alb-https-certificate
# create files (README and docs/step-by-step-guide.md) and place images in docs/images/

git init
git add .
git commit -m "Initial docs: ACM + ALB HTTPS guide"
# create remote repo on GitHub (manually or via gh cli)
# gh repo create my-org/aws-ec2-alb-https-certificate --public --source=. --remote=origin
git push -u origin main
```

---

## Notes & next steps

- Replace any placeholder image names with your actual filenames (or rename screenshots to match the list above).
- If you want, I can: generate the actual markdown files as separate files (one per file) and prepare a downloadable ZIP — tell me and I’ll produce them.
