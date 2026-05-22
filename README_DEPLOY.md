# GitHub Deployment Guide for JAAL TYPING

This project is fully optimized for **GitHub Pages** with a **Convex** backend. Follow these steps to host it in your new repository.

## 1. Project Configuration
The project is already configured with:
- **SPA Architecture**: No server-side dependencies.
- **Hash Routing**: Ensures the site works on page refresh without 404 errors.
- **Relative Asset Paths**: Automatically detects if it's hosted at the root or a sub-folder.
- **Automated Workflow**: Deploys automatically on every push.

## 2. GitHub Repository Secrets
For the contact form and automated builds to work, you **MUST** add these two secrets to your new GitHub repository:

1. Go to **Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
2. Add **`VITE_CONVEX_URL`**:
   - Get this from your Convex dashboard or your `.env.local` file.
   - Example: `https://happy-monkey-123.convex.cloud`
3. Add **`CONVEX_DEPLOY_KEY`**:
   - Generate this in your Convex dashboard under **Settings** > **Deployment Keys**.
   - This allows GitHub to update your backend functions automatically.

## 3. GitHub Pages Settings
1. Go to **Settings** > **Pages**.
2. Under **Build and deployment** > **Source**, ensure it is set to **"GitHub Actions"**.
3. (Optional) If using a custom domain, enter it in the **Custom domain** field.

## 4. How to Push
Once you've created your new empty repository on GitHub:

```bash
# Initialize git if needed
git init
git add .
git commit -m "Initial commit for JAAL TYPING"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

## 5. Contact Information
The site is pre-configured with:
- **Email**: jaaltyping@gmail.com
- **WhatsApp**: +974 5529 3553
- **Location**: Al Khor, Qatar
