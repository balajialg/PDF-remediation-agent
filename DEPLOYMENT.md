# Deploying PDF Remediation Agent to Vercel

This guide covers everything you need to do **after merging the PR** to get the application live at your custom domain (e.g. `pdf-remediation-service.com`).

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Option A — Deploy via Vercel Dashboard (recommended)](#option-a--deploy-via-vercel-dashboard-recommended)
- [Option B — Deploy via Vercel CLI](#option-b--deploy-via-vercel-cli)
- [Set the SECRET_KEY Environment Variable](#set-the-secret_key-environment-variable)
- [Connect a Custom Domain](#connect-a-custom-domain)
- [Verify the Deployment](#verify-the-deployment)
- [Continuous Deployment (future pushes)](#continuous-deployment-future-pushes)
- [Troubleshooting](#troubleshooting)
- [Known Limitations on Vercel](#known-limitations-on-vercel)

---

## Prerequisites

Before you start, make sure you have:

| Requirement | Notes |
|-------------|-------|
| **Vercel account** | Free at [vercel.com/signup](https://vercel.com/signup). Sign up with your GitHub account for the easiest setup. |
| **GitHub repository** | The `balajialg/PDF-remediation-agent` repo (or your fork) with the PR merged into the default branch (`main`). |
| **Custom domain** (optional) | Purchased from any registrar (e.g. Namecheap, GoDaddy, Google Domains). You will need access to its DNS settings. |
| **Node.js 18+** | Only required for **Option B** (Vercel CLI). Check with `node -v`. Download from [nodejs.org](https://nodejs.org) if needed. |

---

## Option A — Deploy via Vercel Dashboard (recommended)

This is the easiest path and requires no local tooling.

### Step 1 — Sign in to Vercel

Go to [vercel.com](https://vercel.com) and click **Log In**. Choose **Continue with GitHub** and authorise Vercel to access your GitHub account.

### Step 2 — Import the repository

1. From the Vercel Dashboard, click **Add New… → Project**.
2. Under **Import Git Repository**, find `PDF-remediation-agent` in the list and click **Import**.
   - If the repository is not listed, click **Adjust GitHub App Permissions** and grant Vercel access to it.

### Step 3 — Configure the project

On the **Configure Project** screen:

| Setting | Value |
|---------|-------|
| **Framework Preset** | Leave as **Other** (Vercel auto-detects the `vercel.json`) |
| **Root Directory** | Leave blank (project root) |
| **Build & Output Settings** | Leave all defaults |
| **Environment Variables** | Add `SECRET_KEY` — see [Set the SECRET_KEY Environment Variable](#set-the-secret_key-environment-variable) |

### Step 4 — Deploy

Click **Deploy**. Vercel will:

1. Clone your repository.
2. Install the Python dependencies listed in `requirements.txt`.
3. Build a serverless function from `app.py`.
4. Assign a public preview URL (e.g. `pdf-remediation-agent-xyz.vercel.app`).

The build typically takes 1–3 minutes. You can watch live logs in the **Deployments** tab.

### Step 5 — Confirm the deployment succeeded

Once the status shows ✅ **Ready**, click **Visit** to open the live URL. You should see the **PDF Accessibility Engine** upload page.

---

## Option B — Deploy via Vercel CLI

Use this approach if you prefer working from the terminal.

### Step 1 — Install the Vercel CLI

```bash
npm install -g vercel
```

Verify the installation:

```bash
vercel --version
```

### Step 2 — Log in

```bash
vercel login
```

Follow the browser prompt to authenticate with your Vercel account.

### Step 3 — Clone the repository (if you haven't already)

```bash
git clone https://github.com/balajialg/PDF-remediation-agent.git
cd PDF-remediation-agent
```

Make sure you are on the default branch with the merged PR:

```bash
git pull origin main
```

### Step 4 — Run the deployment wizard

```bash
vercel
```

Answer the interactive prompts:

| Prompt | Recommended answer |
|--------|--------------------|
| Set up and deploy? | `Y` |
| Which scope? | Select your Vercel account / team |
| Link to existing project? | `N` (first time) |
| Project name | `pdf-remediation-agent` (or your preferred name) |
| In which directory is your code located? | `.` (current directory) |
| Want to modify settings? | `N` |

### Step 5 — Promote to production

The previous step creates a **Preview** deployment. To publish it as the live production URL, run:

```bash
vercel --prod
```

---

## Set the SECRET_KEY Environment Variable

Flask uses `SECRET_KEY` to sign session cookies. Without a fixed value it regenerates on every cold-start, which can cause unexpected behaviour. Set it once so it persists across all deployments.

### Via the Vercel Dashboard

1. Open your project in the [Vercel Dashboard](https://vercel.com/dashboard).
2. Go to **Settings → Environment Variables**.
3. Click **Add**.
4. Fill in the fields:
   - **Key**: `SECRET_KEY`
   - **Value**: a long random string, e.g. the output of `python -c "import secrets; print(secrets.token_hex(32))"`
   - **Environments**: tick **Production**, **Preview**, and **Development**.
5. Click **Save**.
6. **Redeploy** the project so the new variable takes effect:
   - Go to the **Deployments** tab.
   - Click the three-dot menu on the latest deployment → **Redeploy**.

### Via the Vercel CLI

```bash
# Add for all environments at once
vercel env add SECRET_KEY production
vercel env add SECRET_KEY preview
vercel env add SECRET_KEY development
```

Enter the same random string when prompted. Then redeploy:

```bash
vercel --prod
```

---

## Connect a Custom Domain

### Step 1 — Add the domain in Vercel

1. Open your project in the [Vercel Dashboard](https://vercel.com/dashboard).
2. Go to **Settings → Domains**.
3. Enter `pdf-remediation-service.com` (and optionally `www.pdf-remediation-service.com`) and click **Add**.

Vercel will display the DNS records you need to set up at your domain registrar:

| Type | Name | Value |
|------|------|-------|
| `A` | `@` | `76.76.21.21` |
| `CNAME` | `www` | `cname.vercel-dns.com` |

> **Tip:** If your registrar does not support `CNAME` flattening at the root (`@`), use the `A` record for the root domain and the `CNAME` for `www`.

### Step 2 — Update DNS at your registrar

Log in to your domain registrar (e.g. Namecheap, GoDaddy, Cloudflare) and add or update the DNS records shown in Step 1.

DNS changes can take **a few minutes to 48 hours** to propagate worldwide. Vercel checks automatically and will show a ✅ green checkmark once the domain is verified.

### Step 3 — SSL certificate (automatic)

Vercel provisions a free TLS/SSL certificate via Let's Encrypt automatically once the domain is verified. No action is required on your part.

### Step 4 — Set a primary domain (optional)

If you added both the apex domain and `www`, you can choose which one is canonical:

1. In **Settings → Domains**, click the three-dot menu next to the domain you want as primary.
2. Select **Set as Primary Domain**.

Vercel will redirect the other variant to the primary one.

---

## Verify the Deployment

After deployment and DNS propagation, run through the following checklist:

- [ ] `https://pdf-remediation-service.com` opens the upload page without SSL warnings.
- [ ] Uploading a PDF file triggers analysis and redirects to the report page.
- [ ] The accessibility score and issue list appear correctly.
- [ ] "Fix Title" and "Fix Language" auto-fix actions work and update the score.
- [ ] "Download PDF" serves the remediated file.
- [ ] Navigating directly to a report URL (e.g. after a browser refresh) still loads the report (session persistence test).

---

## Continuous Deployment (future pushes)

Once the project is linked to GitHub, **every push to the default branch automatically triggers a new Production deployment**. No manual steps are needed.

Pull requests also get their own **Preview deployment** URL (e.g. `pdf-remediation-agent-git-my-branch-xyz.vercel.app`) so you can review changes before merging.

To disable automatic deployments, go to **Settings → Git → Ignored Build Step** and add a condition, or turn off **Auto-Deploy** in **Settings → Git**.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Build fails with `ModuleNotFoundError`** | Make sure `requirements.txt` is in the repository root and lists all dependencies. Run `pip install -r requirements.txt` locally to verify. |
| **504 Gateway Timeout on large PDFs** | Vercel's Hobby plan has a 10-second function timeout. Upgrade to the Pro plan (60 s) or optimise the PDF before uploading. |
| **"Session not found" after a page refresh** | Session data is stored in the local `/tmp` directory of each serverless instance. A different instance (or a new cold-start) will not have the uploaded file. Re-upload the PDF. On the free Hobby plan this is expected behaviour. |
| **Domain shows "Invalid Configuration"** | Double-check that the `A` / `CNAME` records at your registrar exactly match the values shown in **Vercel → Settings → Domains**. Allow up to 48 hours for propagation. |
| **SSL certificate not issued** | Ensure the DNS records are correct and have propagated. Vercel retries certificate provisioning automatically every few minutes. |
| **Environment variable not picked up** | After adding or changing an environment variable in the Dashboard, you must **redeploy** the project for the change to take effect. |
| **OCR action returns "0 pages processed"** | Tesseract is not available in Vercel's runtime environment. All other features work normally. |

---

## Known Limitations on Vercel

| Limitation | Detail |
|------------|--------|
| **Ephemeral file system** | Uploaded PDFs and session metadata are stored in `/tmp/pdf_a11y_engine` on the serverless instance. This storage is local to each instance and is cleared between deployments or when an instance is recycled. For a persistent multi-user service, consider integrating a cloud storage provider such as AWS S3 or Vercel Blob. |
| **No OCR** | The Tesseract binary is not available in Vercel's Python runtime. The "OCR & Tag" action reports 0 pages processed. All other features (analysis, fix title, fix language, download) work normally. |
| **Function timeout** | Hobby plan: 10 seconds. Pro plan: 60 seconds. Very large or complex PDFs may exceed the limit. |
| **No persistent sessions across instances** | Vercel can spin up multiple serverless instances. A request handled by a different instance than the one that processed the upload will not find the session on disk. |
