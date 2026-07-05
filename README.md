# HOW Proxy

Anthropic API proxy for the Bayt al-Hikmah House of Wisdom platform.

## Deploy to Railway

1. Push this repo to GitHub
2. In Railway: New Project → Deploy from GitHub → select this repo
3. Add environment variables:
   - `ANTHROPIC_API_KEY` = your sk-ant-... key
   - `ALLOWED_ORIGINS` = https://yourdomain.com,https://www.yourdomain.com
   - `NODE_ENV` = production
4. Railway auto-deploys and gives you a URL like `how-proxy-production.up.railway.app`

## Update the platform

In `how_platform_v2.html`, find:
```
var API_URL = 'https://api.anthropic.com/v1/messages';
```
Replace with:
```
var API_URL = 'https://your-railway-url.up.railway.app/api/generate';
```

## Local use

The platform still works locally — it detects `anthropic.com` in the URL
and uses the API key stored in localStorage directly.
