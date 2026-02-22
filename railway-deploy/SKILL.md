---
name: railway-deploy
description: Install Railway CLI, authenticate, and deploy the current project to Railway
---

# railway-deploy

Deploy the current project to Railway via the CLI.

## When to use

Use when the user wants to deploy their project to Railway, set up Railway for a project, or manage Railway deployments from the terminal.

## Instructions

### 1. Check if Railway CLI is installed

```bash
railway --version
```

If not installed, install via Homebrew (macOS):

```bash
brew install railway
```

Or via the official install script (any OS):

```bash
curl -fsSL https://railway.com/install.sh | sh
```

### 2. Authenticate

```bash
railway login
```

This opens a browser for OAuth login. If running in a headless environment or CI, use a token instead:

```bash
railway login --token <RAILWAY_TOKEN>
```

Verify authentication:

```bash
railway whoami
```

### 3. Link the project

If this is the first deploy, initialize or link to a Railway project:

```bash
railway link
```

This will prompt to select an existing project or create a new one. Follow the interactive prompts.

### 4. Set environment variables (if needed)

Add any required environment variables before deploying:

```bash
railway variables set KEY=VALUE
```

To bulk-set from a `.env` file:

```bash
railway variables set $(cat .env | grep -v '^#' | xargs)
```

### 5. Deploy

```bash
railway up
```

This builds and deploys the project. Wait for the deployment to complete.

### 6. Get the deployment URL

```bash
railway domain
```

If no domain is assigned yet, generate one:

```bash
railway domain create
```

### 7. Verify

Open the deployment URL in the browser or check status:

```bash
railway status
```

## Troubleshooting

- **Build fails:** Check `railway logs` for errors
- **Port issues:** Ensure the app listens on `$PORT` (Railway sets this automatically)
- **Not linked:** Run `railway link` to re-link the project
- **Auth expired:** Run `railway login` again
