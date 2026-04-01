# Telegram Lead Capture Pipeline

Automatically extract MCA lead data from images sent to a Telegram group and push it into your GoHighLevel CRM.

**Send a photo → AI reads it → Data appears in GHL.** No manual data entry.

---

## Quick Start

1. Read the **[Deployment Guide](DEPLOYMENT_GUIDE.md)** — step-by-step setup (~30 min)
2. Set up your **[GHL Custom Fields](docs/GHL_CUSTOM_FIELDS.md)** — fields the pipeline populates
3. If anything goes wrong, check the **[Troubleshooting Guide](docs/TROUBLESHOOTING.md)**

---

## What's In This Package

| File | Purpose |
|------|---------|
| `Dockerfile` | Pulls the pipeline image (Railway uses this to deploy) |
| `railway.toml` | Railway deployment configuration |
| `.env.example` | All configuration variables — copy to `.env` |
| `DEPLOYMENT_GUIDE.md` | Full setup walkthrough |
| `docs/GHL_CUSTOM_FIELDS.md` | Custom fields to create in GHL |
| `docs/TROUBLESHOOTING.md` | Common issues and fixes |

---

## What Gets Extracted From Images

| Category | Fields |
|----------|--------|
| **Business** | Legal name, DBA, EIN, address, phone, industry, start date |
| **Owner** | Name, phone, email, home address |
| **Financials** | Monthly revenue, avg daily balance, 3-month true revenue |
| **Credit** | FICO scores (owner 1 & 2) |
| **MCA History** | Current funder, daily payment, remaining balance |
| **Statement Numbers** | Masked account/statement identifiers |

---

## Monthly Costs

| Service | Estimated Cost |
|---------|---------------|
| Railway hosting | ~$5/month |
| Claude AI (100 images/day) | ~$30-90/month |
| Telegram | Free |
| GHL | Your existing plan |
