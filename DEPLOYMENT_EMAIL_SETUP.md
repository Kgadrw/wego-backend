# Email Setup for Deployed Servers

This guide explains how to configure email functionality on deployed servers (Render, Heroku, Railway, etc.).

## Why Emails Might Not Work on Deployed Servers

1. **Environment Variables Not Set**: Deployed servers don't use `.env` files. You must set environment variables in your hosting platform's dashboard.

2. **Short Timeouts**: The original code had 5-second timeouts which were too short for some SMTP servers. This has been increased to 30 seconds.

3. **Network Restrictions**: Some hosting providers block SMTP ports or have firewall restrictions.

4. **Gmail App Passwords**: If using Gmail, you MUST use an App Password, not your regular password.

## Step-by-Step Setup

### 1. Get Your SMTP Credentials

#### For Gmail:
1. Go to https://myaccount.google.com
2. Enable **2-Step Verification** (required)
3. Go to **Security** → **App passwords**
4. Generate an App Password for "Mail"
5. Copy the 16-character password

#### For Other Providers:
- **Outlook**: Use your regular password
- **Yahoo**: Generate an App Password
- **Custom SMTP**: Use your provider's credentials

### 2. Set Environment Variables in Your Hosting Platform

**For Render:**
1. Go to your service dashboard
2. Click on **Environment** tab
3. Add these variables:
   ```
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=your-email@gmail.com
   SMTP_PASS=your-app-password
   ```

**For Heroku:**
1. Go to your app dashboard
2. Click **Settings** → **Config Vars**
3. Add the same variables as above

**For Railway:**
1. Go to your project dashboard
2. Click on your service → **Variables** tab
3. Add the same variables as above

**For Vercel:**
1. Go to your project dashboard
2. Click **Settings** → **Environment Variables**
3. Add the same variables as above

### 3. Verify Configuration

After setting environment variables:
1. **Redeploy your server** (environment variables require a restart)
2. Check your server logs for:
   - `✅ Email server is ready to take our messages` (success)
   - `⚠️ SMTP credentials not configured` (variables not set)
   - `❌ Email authentication failed` (wrong credentials)

### 4. Test Email Sending

1. Create a test order through your frontend
2. Check server logs for email sending status
3. Check the customer's email inbox (and spam folder)

## Common Issues and Solutions

### Issue: "SMTP credentials not configured"
**Solution:**
- Verify all 4 environment variables are set: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`
- Make sure there are no typos in variable names
- Redeploy your server after adding variables

### Issue: "Email authentication failed" (EAUTH)
**Solution:**
- For Gmail: Make sure you're using an App Password, not your regular password
- Verify 2-Step Verification is enabled for Gmail
- Check that `SMTP_USER` and `SMTP_PASS` are correct
- Try regenerating the App Password

### Issue: "Connection refused" (ECONNREFUSED)
**Solution:**
- Verify `SMTP_HOST` is correct (e.g., `smtp.gmail.com`)
- Verify `SMTP_PORT` is correct (587 for most providers)
- Check if your hosting provider blocks SMTP ports
- Try port 465 with `secure: true` (update code if needed)

### Issue: "Connection timeout" (ETIMEDOUT)
**Solution:**
- Check your server's network connectivity
- Verify SMTP server is accessible from your hosting provider
- Some providers block SMTP - consider using a service like SendGrid or Mailgun

### Issue: Emails go to spam
**Solution:**
- Use a professional email service (SendGrid, Mailgun, AWS SES)
- Set up SPF and DKIM records for your domain
- Use a custom domain email instead of Gmail

## Alternative: Use Email Service Providers

For production, consider using dedicated email services:

### SendGrid (Recommended)
```env
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your-sendgrid-api-key
```

### Mailgun
```env
SMTP_HOST=smtp.mailgun.org
SMTP_PORT=587
SMTP_USER=your-mailgun-username
SMTP_PASS=your-mailgun-password
```

### AWS SES
```env
SMTP_HOST=email-smtp.us-east-1.amazonaws.com
SMTP_PORT=587
SMTP_USER=your-aws-access-key
SMTP_PASS=your-aws-secret-key
```

## Debugging Tips

1. **Check Server Logs**: Look for email-related messages in your deployment logs
2. **Test Locally First**: Set up `.env` file locally and test before deploying
3. **Use Email Testing**: Services like Mailtrap can help test emails without sending real ones
4. **Check Spam Folder**: Always check spam/junk folders when testing

## Security Notes

⚠️ **Never commit environment variables to git!**
- Always use your hosting platform's environment variable settings
- Keep `.env` files in `.gitignore`
- Rotate passwords regularly
- Use App Passwords instead of main passwords when possible
