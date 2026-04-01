# Troubleshooting

---

## Quick Health Check

1. **Is the app running?** Visit `https://your-app.up.railway.app/health`
   - Should return `{"status": "healthy"}`
   - If it doesn't load → app is down, check Railway deployment logs

2. **Is the webhook connected?** Visit:
   ```
   https://api.telegram.org/bot{YOUR_BOT_TOKEN}/getWebhookInfo
   ```
   - `url` should show your Railway URL
   - Check `last_error_message` for issues

---

## Images Sent But Nothing Happens

1. **Bot not receiving messages?**
   - Is the bot an **admin** in the Telegram group? (Required)
   - Re-register the webhook:
     ```
     https://api.telegram.org/bot{TOKEN}/setWebhook?url=https://{URL}/webhook/telegram&secret_token={SECRET}
     ```

2. **Check Railway logs:**
   - Railway > your service > Deployments > latest > View Logs
   - Look for `[PIPELINE]` entries

3. **Common log messages:**
   - `IGNORED: no photo` → Sent text, not a photo
   - `SKIPPED: duplicate` → Image already processed
   - `SKIPPED: low confidence` → AI couldn't read the image clearly
   - `ERROR` → Check the error details in logs

---

## Error: 403 Forbidden

The webhook secret doesn't match. The `secret_token` in your Telegram webhook URL must **exactly match** the `WEBHOOK_SECRET` in Railway env vars.

Fix: Re-register the webhook with the correct secret.

---

## Error: Claude API (401 / Authentication)

- Verify `CLAUDE_API_KEY` starts with `sk-ant-api03-`
- Check you have credits at [console.anthropic.com](https://console.anthropic.com)
- Generate a new key if needed

---

## Error: GHL API (401 / 422 / 429)

- **401:** Check `GHL_API_KEY` starts with `pit-` and the integration is active
- **422:** Usually a data format issue — contact is still created but one field was skipped
- **429:** Rate limited — the pipeline retries automatically (up to 3 times)

---

## Duplicate Contacts

The pipeline matches leads by: EIN > Phone > Email > Business Name > Chat ID

If the same lead creates two contacts, the documents didn't share any matching identifiers. Send multiple documents for the same lead in quick succession — the pipeline groups them automatically.

---

## Source Documents Not Uploading

> **Note:** Only **credit scrub** images are uploaded to Source Documents. MCA applications, bank statements, and other document types are extracted but not attached. If you sent a non-credit-scrub image, this is expected.

- Is the "Source Documents" custom field created as **File Upload** type?
- Does your GHL integration have the `forms.write` scope?
- Was the document actually a credit scrub? Check Railway logs for `IMAGE_SKIP_UPLOAD` entries.

---

## Need More Help?

If you're seeing issues not listed here, check the Railway logs (Deployments > View Logs) and send us a screenshot of the error. We can help debug remotely.
