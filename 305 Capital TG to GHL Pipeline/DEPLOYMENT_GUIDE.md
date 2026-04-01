# Deployment Guide — Telegram Lead Capture Pipeline

This guide walks you through deploying the pipeline on Railway. You'll have it running in about 30 minutes.

---

## What This System Does

1. You send a photo of an MCA lead document (application, bank statement, credit report) to a Telegram group
2. AI reads the image and extracts all business info, owner details, financials, credit scores, MCA history
3. The data is automatically pushed into your GoHighLevel CRM — new contact or update to an existing one
4. Credit scrub images are attached to the contact record for reference

No manual data entry. No duplicates. Works with blurry photos, screenshots, and any document format.

---

## What You Need

| Service | Cost | What You'll Get |
|---------|------|----------------|
| **Telegram** | Free | Bot Token |
| **Anthropic Claude** | ~$0.01-0.03 per image | API Key |
| **GoHighLevel** | Your existing plan | API Key + Location ID |
| **Railway** | ~$5/month | Hosts the application |

---

## Step 1: Create Your Telegram Bot

1. Open Telegram and search for **@BotFather**
2. Send `/newbot`
3. Pick a name (e.g., "MCA Lead Bot") and a username (must end in `bot`)
4. BotFather replies with your **Bot Token** — save it:
   ```
   1234567890:ABCdefGHIjklMNOpqrsTUVwxyz
   ```
5. Create a Telegram group for your leads (or use an existing one)
6. Add the bot to the group and make it an **admin**

---

## Step 2: Get Your Claude API Key

1. Go to [console.anthropic.com](https://console.anthropic.com) and create an account
2. Go to **API Keys** > **Create Key** — name it "Lead Pipeline"
3. Copy the key (starts with `sk-ant-api03-`)
4. Go to **Plans & Billing** and add at least $5 in credits

---

## Step 3: Get Your GHL Credentials

### API Key (Private Integration)

1. In GHL, go to **Settings** > **Integrations** > **Private Integrations**
2. Click **Create Private Integration**
3. Name it "Telegram Lead Pipeline"
4. Enable these scopes:
   - `contacts.readonly`
   - `contacts.write`
   - `locations.readonly`
   - `locations/customFields.readonly`
   - `locations/customFields.write`
   - `forms.write`
5. Save and copy the API key (starts with `pit-`)

### Location ID

Look at your GHL URL — the Location ID is in the path:
```
https://app.gohighlevel.com/v2/location/aBcDeFgHiJkLmNoPqRsT/...
                                        ^^^^^^^^^^^^^^^^^^^^
```

### Create Custom Fields

You need to create specific custom fields in your GHL location. See the **[GHL Custom Fields Guide](docs/GHL_CUSTOM_FIELDS.md)** for the complete list with names and types.

> After creating the fields, just let us know you're done. We'll pull the field IDs on our end and configure the pipeline for your location — no extra steps needed from you.

---

## Step 4: Deploy to Railway

### 4a. Create a Railway Account

1. Go to [railway.app](https://railway.app) and sign up with GitHub
2. You get a $5 free trial

### 4b. Create a Private GitHub Repository

You need a GitHub account. If you don't have one, sign up at [github.com](https://github.com) (free).

1. Go to [github.com/new](https://github.com/new)
2. **Repository name:** `lead-pipeline` (or whatever you'd like)
3. **Visibility:** Select **Private**
4. **DO NOT** check "Add a README" or any other options
5. Click **Create repository**

### 4c. Upload the Files

1. Unzip the folder we sent you
2. On your new empty repo page, click **"uploading an existing file"** (the link in the middle of the page)
3. Drag and drop **everything** from the unzipped folder into the upload area
4. At the bottom, click **Commit changes**

### 4d. Connect Railway to Your Repository

1. In Railway, click **New Project** > **Deploy from GitHub repo**
2. If prompted, connect your GitHub account and give Railway access to your `lead-pipeline` repo
3. Select the repo you just created
4. Railway will build and deploy automatically

### 4e. Set Environment Variables

1. In Railway, click your service > **Variables** tab
2. Add each variable from the table below:

| Variable | Value | Required |
|----------|-------|----------|
| `TELEGRAM_BOT_TOKEN` | Your bot token from Step 1 | **Yes** |
| `CLAUDE_API_KEY` | Your Claude key from Step 2 | **Yes** |
| `GHL_API_KEY` | Your GHL pit- key from Step 3 | **Yes** |
| `GHL_LOCATION_ID` | Your location ID from Step 3 | **Yes** |
| `WEBHOOK_SECRET` | Any random string you make up | **Yes** |
| `LOG_LEVEL` | `INFO` | No |
| `ADMIN_API_KEY` | Any random string for admin access | No |
| `MIN_CONFIDENCE_THRESHOLD` | `0.25` | No |

> **WEBHOOK_SECRET tip:** Use any random phrase like `my-pipeline-secret-2024`. You'll use this exact same string in Step 5.

3. Railway will automatically redeploy with your variables

### 4f. Get Your Public URL

1. In Railway, click your service > **Settings** > **Networking**
2. Click **Generate Domain**
3. Copy the URL — it looks like: `your-app.up.railway.app`

### 4g. Verify It's Running

Open your browser and go to:
```
https://your-app.up.railway.app/health
```

You should see:
```json
{"status": "healthy", "database": "connected", "message": "Ready to process images"}
```

---

## Step 5: Connect Telegram to Your Pipeline

Paste this URL into your browser (replace the three placeholders):

```
https://api.telegram.org/bot{YOUR_BOT_TOKEN}/setWebhook?url=https://{YOUR_RAILWAY_URL}/webhook/telegram&secret_token={YOUR_WEBHOOK_SECRET}
```

**Example:**
```
https://api.telegram.org/bot1234567890:ABCdefGHI/setWebhook?url=https://my-app.up.railway.app/webhook/telegram&secret_token=my-pipeline-secret-2024
```

You should see:
```json
{"ok": true, "result": true, "description": "Webhook was set"}
```

### Verify the webhook:
```
https://api.telegram.org/bot{YOUR_BOT_TOKEN}/getWebhookInfo
```

---

## Step 6: Test It

1. Send a photo of an MCA application to your Telegram group
2. Wait 10-30 seconds
3. Check GHL — a new contact should appear with extracted data
4. Send the same image again — it should be skipped (duplicate detection)

---

## You're Live!

Every photo sent to your Telegram group will automatically be extracted and pushed to GHL.

---

## Monitoring & Maintenance

### View Logs

The easiest way to check what's happening:

In Railway: click your service > **Deployments** > latest deployment > **View Logs**

---

## Updates

When we release updates, your Railway app will be updated automatically (or we'll notify you to redeploy). No action required on your part — the Dockerfile pulls the latest version.

To manually pull the latest version:
1. In Railway, click your service
2. Click **Deployments** > **Redeploy** on the latest deployment

---

## Costs Estimate

| Service | Monthly Cost |
|---------|-------------|
| Railway hosting | ~$5 |
| Claude AI (100 images/day) | ~$30-90 |
| Telegram | Free |
| GHL | Your existing plan |
| **Total** | **~$35-95/month** |

---

## Troubleshooting

See the **[Troubleshooting Guide](docs/TROUBLESHOOTING.md)** for common issues.

**Quick checks:**
- App running? → Visit `/health`
- Webhook connected? → Visit `https://api.telegram.org/bot{TOKEN}/getWebhookInfo`
- Bot is admin in group? → Required for the bot to see messages
- API keys correct? → Check Railway Variables tab
- Custom fields created? → See [GHL Custom Fields guide](docs/GHL_CUSTOM_FIELDS.md)
