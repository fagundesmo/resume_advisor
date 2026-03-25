# Resume Advisor

A personal tool that scores your resume against any job description (0-100), gives you an honest assessment, and rewrites your resume if the fit is worth applying.

## What it does

1. **Upload resume** (PDF or Word) + paste a job URL
2. **Get a fit score** (0-100) with specific strengths, gaps, and a verdict
3. **Get a tailored rewrite** if the score is 16+
4. **Get a general critique** of your resume anytime

## Deploy to Netlify (10 minutes)

### Step 1: Get an Anthropic API key

1. Go to https://console.anthropic.com
2. Sign up or log in
3. Go to **API Keys** and create a new key
4. Copy it — you'll need it in Step 4

> **Cost**: Each resume assessment costs roughly $0.02-0.05 in API usage. A rewrite adds another $0.03-0.05. Very cheap.

### Step 2: Push to GitHub

```bash
cd resume-advisor
git init
git add .
git commit -m "initial commit"
```

Create a new repo on GitHub (private is fine), then:

```bash
git remote add origin https://github.com/YOUR_USERNAME/resume-advisor.git
git branch -M main
git push -u origin main
```

### Step 3: Deploy on Netlify

1. Go to https://app.netlify.com
2. Click **"Add new site"** → **"Import an existing project"**
3. Connect your GitHub and select the `resume-advisor` repo
4. Netlify will auto-detect the build settings from `netlify.toml`. Just click **Deploy**.

### Step 4: Add your API key

1. In Netlify, go to your site → **Site configuration** → **Environment variables**
2. Click **"Add a variable"**
3. Key: `ANTHROPIC_API_KEY`
4. Value: paste your Anthropic API key from Step 1
5. Click **Save**
6. Go to **Deploys** → **Trigger deploy** → **Deploy site**

### Done!

Your site is live at `https://your-site-name.netlify.app`. Bookmark it and use it whenever you're evaluating a job.

## Run locally (optional)

```bash
npm install
```

Create a `.env` file:
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

Install the Netlify CLI and run:
```bash
npm install -g netlify-cli
netlify dev
```

This runs both the frontend and the serverless function locally.

## Security

Your API key is **never exposed** to the browser. All API calls route through a Netlify serverless function (`netlify/functions/claude.mjs`) that keeps the key server-side. Your resume data is sent to the Anthropic API for processing but is not stored anywhere.

## Costs

- Anthropic Claude Sonnet: ~$3 per 1M input tokens, ~$15 per 1M output tokens
- Each full assessment + rewrite cycle uses roughly 5K-10K tokens total
- **Estimated cost per job evaluation: $0.05-0.10**
- Netlify free tier covers 125K function invocations/month (you'd need to evaluate 1000+ jobs to hit that)
