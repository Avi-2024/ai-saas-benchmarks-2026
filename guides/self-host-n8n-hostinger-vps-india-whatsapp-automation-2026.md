# How to Self-Host n8n on an Indian VPS Under ₹500/Month for WhatsApp & Google Sheets Automation

> Step-by-step 2026 Docker Compose tutorial for Indian freelancers and startups to self-host n8n workflow automation under Rs 500/month with SSL, WhatsApp Cloud API, and Google Sheets.

**Full Interactive Guide & Benchmarks:** [https://nexilolabs.com/self-host-n8n-hostinger-vps-india-whatsapp-automation-2026/](https://nexilolabs.com/self-host-n8n-hostinger-vps-india-whatsapp-automation-2026/)

---

Paying ₹3,000–₹8,000 every month for Zapier or Make tasks burns through freelance margins rapidly when your workflows simply connect **IndiaMART / website contact forms -> Google Sheets -> WhatsApp Business Cloud API alerts**. Self-hosting open-source **n8n** on an affordable Linux KVM VPS (Mumbai or Singapore edge) under ₹450–₹500/month eliminates per-task metering completely.

---

## Minimum Specs & Monthly Cost Breakdown in INR

| Resource | Recommended Minimum | Approx. INR Cost |
| --- | --- | --- |
| VPS Compute (2 vCPU, 4 GB RAM NVMe) | Ubuntu 24.04 LTS KVM (Mumbai / Bengaluru edge) | ₹400 – ₹550 / mo (annual billing) |
| n8n Community Docker | Unlimited workflows & internal execution nodes | ₹0 (Fair-code open source) |
| AI Step API ( Gemini 2.0 Flash ) | Free rate-limited developer tier or pay-per-token | ₹0 – ₹150 / mo |

## Production Docker Compose Starter (With HTTPS Reverse Proxy)

`services:
  caddy:
    image: caddy:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    environment:
      - N8N_HOST=auto.yourdomain.in
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://auto.yourdomain.in/
      - GENERIC_TIMEZONE=Asia/Kolkata
      - EXECUTIONS_DATA_PRUNE=true
      - EXECUTIONS_DATA_MAX_A

---

Read the complete up-to-date benchmark and FAQ on **[https://nexilolabs.com/self-host-n8n-hostinger-vps-india-whatsapp-automation-2026/](https://nexilolabs.com/self-host-n8n-hostinger-vps-india-whatsapp-automation-2026/)**.
