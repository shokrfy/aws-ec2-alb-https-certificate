# Step-by-step guide — EC2 + ALB + HTTPS (ACM) 📚

This guide contains inline screenshots and short captions (with emojis) to make the flow easy to follow. All images live under `docs/images/` and are already embedded below.

---

## Prerequisites ✅
- AWS account with permissions for ACM, EC2, and Route 53 (or access to your DNS provider).
- At least one EC2 instance running a web server on port 80 (for target registration).
- (Optional) a domain name if you want a public certificate.

---

## Step 1 — Request a certificate in ACM 🔒

1. Open **AWS Certificate Manager (ACM)**.
2. Click **Request a certificate → Request a public certificate**.

![ACM Request](docs/images/01-acm-dashboard.png)
> Screenshot: ACM dashboard. Click *Request a certificate* to start. ✨

3. Enter your domain name (for example `example.com`) and choose **DNS validation**.

![Enter domain](docs/images/02-acm-request-certificate.png)
> Screenshot: enter the domain and select DNS validation. 🧾

4. Copy the CNAME validation record (Name + Value) shown by ACM.

![CNAME values](docs/images/03-acm-domain-validation.png)
> Screenshot: the CNAME values you must add to your DNS provider. 🌐

> Note: If your domain is hosted in Route 53 you can click **Create records in Route 53** and ACM will add the CNAME automatically. If not, add it manually at your DNS registrar (Namecheap, GoDaddy, Cloudflare, etc.). 🛠️

---

## Step 2 — Create a Target Group 🎯

1. Open **EC2 → Target Groups → Create target group**.
2. Choose **Target type: Instances**, protocol **HTTP**, port **80**, and select your VPC.
3. Configure health check path `/` and create the target group.

![Create Target Group](docs/images/11-tg-create.png)
> Screenshot: Target Group creation settings. After creating, register your EC2 instances. ✅

![TG Created](docs/images/12-tg-created.png)
> Screenshot: target group created (no registered targets shown in this example).

---

## Step 3 — Create an Application Load Balancer (ALB) ⚖️

1. Open **EC2 → Load Balancers → Create load balancer** and choose **Application Load Balancer**.

![Choose LB type](docs/images/06-lb-choose-type.png)
> Screenshot: choose *Application Load Balancer* (ALB).

2. Fill basic configuration: name, scheme `Internet-facing`, IP type `IPv4`.

![Basic configuration](docs/images/07-lb-basic-config.png)
> Screenshot: basic ALB settings. Pick a clear name to identify the LB. 🏷️

3. Network mapping: select the VPC and at least two public subnets in different AZs.

![Network mapping](docs/images/08-lb-network-mapping.png)
> Screenshot: choose 2+ subnets for high availability. 🌍

4. Security groups: attach or create an SG that allows inbound **80** and **443**.

![Security groups](docs/images/09-lb-security-groups.png)
> Screenshot: attach security group(s) to the ALB. 🔐

5. Listeners and routing: add default Listener **HTTP:80** and forward to the target group.

![Listener HTTP 80](docs/images/10-lb-listener-80.png)
> Screenshot: default HTTP listener forwards to your TG. 🔁

6. Review and create the load balancer. Wait a few minutes for provisioning.

![Provisioning](docs/images/13-lb-provisioning.png)
> Screenshot: ALB provisioning state. ⏳

---

## Step 4 — Attach HTTPS listener and ACM certificate 🔐

1. On the ALB page open **Listeners → Add listener**.
2. Choose **Protocol: HTTPS**, **Port: 443**.
3. Under **Default SSL certificate**, choose the ACM certificate (once **Issued**).

![Add HTTPS listener](docs/images/14-lb-add-https-listener.png)
> Screenshot: add an HTTPS listener to the ALB. 🔒

![Listener settings - HTTPS](docs/images/15-listener-https-settings.png)
> Screenshot: HTTPS listener settings (port 443).

4. Default action: forward to your target group

![Forward to TG](docs/images/16-listener-forward-to-tg.png)
> Screenshot: the HTTPS listener should forward traffic to the existing target group. 🔄

---

## Step 5 — DNS configuration 🌐

1. Copy the ALB DNS name from the ALB details page.
2. Create an A (alias) or CNAME record in your DNS provider pointing your domain to the ALB DNS name.
3. If DNS validation was used for ACM, ensure the CNAME validation record exists — when visible publicly the certificate will become **Issued** and HTTPS will work.

---

## Step 6 — Verification ✅

- Visit `https://your-domain.example` and check the browser lock icon and certificate details.
- If you don't have a domain, you can still test `http://ALB-DNS-Name` for HTTP. HTTPS requires an issued certificate attached to ALB.

---

## Troubleshooting 🔎

- **ACM Pending validation**: confirm the CNAME is added to public DNS and there are no TTL delays or DNS propagation issues.
- **ALB 503 or 502**: check target group health and that instances accept traffic on the health-check path.
- **Certificate errors**: ensure the certificate is in the same region as ALB (except CloudFront requires us-east-1) and is selected on the listener.

---

*End of guide.*
