# All Star Irrigation — Free System Check CTA Page

## Deploy to Railway in 3 Steps

### Option A: Deploy via GitHub (Recommended)
1. Push this folder to a GitHub repo
2. Go to [railway.app](https://railway.app) → **New Project** → **Deploy from GitHub repo**
3. Select your repo → Railway auto-detects Node.js and deploys
4. Your live URL will appear in the Railway dashboard (e.g. `https://allstar-cta.up.railway.app`)

### Option B: Deploy via Railway CLI
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Inside this project folder:
railway init
railway up
```

## Local Preview
```bash
npm install
npm start
# Open http://localhost:3000
```

## Customization
- **Form submissions**: Edit `server.js` to POST lead data to your CRM, email, or webhook
- **Phone number**: Already set to `(843) 457-0909` — update in `public/index.html` if needed
- **Reviews**: Real Google review quotes can replace the placeholder text in `public/index.html`
