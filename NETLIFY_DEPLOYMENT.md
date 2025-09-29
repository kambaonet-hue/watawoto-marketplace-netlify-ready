# Netlify Deployment Guide

This project has been optimized for deployment on Netlify. Follow these steps to deploy your Watawoto Marketplace application.

## Prerequisites

- GitHub account
- Netlify account (free tier available)
- Node.js 18+ installed locally (for testing)

## Project Structure

This Netlify-ready version includes:
- `netlify.toml` - Netlify configuration file with build settings, redirects, and headers
- `public/_redirects` - Additional SPA routing configuration
- Removed `vercel.json` (Vercel-specific configuration)
- All original project files and dependencies

## Deployment Steps

### Step 1: Push to GitHub

1. Initialize a new Git repository in this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Netlify-ready Watawoto Marketplace"
   ```

2. Create a new repository on GitHub (e.g., `watawoto-marketplace-netlify`)

3. Connect your local repository to GitHub:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/watawoto-marketplace-netlify.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Deploy on Netlify

1. **Login to Netlify**: Go to [netlify.com](https://netlify.com) and sign in

2. **New Site from Git**: Click "New site from Git" on your dashboard

3. **Connect to GitHub**: 
   - Choose "GitHub" as your Git provider
   - Authorize Netlify to access your GitHub account
   - Select your repository (`watawoto-marketplace-netlify`)

4. **Configure Build Settings**:
   - **Branch to deploy**: `main` (or your preferred branch)
   - **Build command**: `npm run build` (auto-detected from netlify.toml)
   - **Publish directory**: `dist` (auto-detected from netlify.toml)
   - **Node version**: 18 (configured in netlify.toml)

5. **Deploy**: Click "Deploy site"

### Step 3: Configure Environment Variables (if needed)

If your application uses environment variables:

1. Go to **Site settings** → **Environment variables**
2. Add your environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_RECAPTCHA_SITE_KEY`
   - Any other environment variables your app requires

### Step 4: Custom Domain (Optional)

1. Go to **Site settings** → **Domain management**
2. Click "Add custom domain"
3. Follow the DNS configuration instructions

## Build Configuration Details

### netlify.toml Features

- **Build Settings**: Configured for Node.js 18 with npm
- **SPA Routing**: All routes redirect to `index.html` for client-side routing
- **Security Headers**: Includes XSS protection, content type options, and CSP
- **Caching**: Optimized caching for static assets and HTML files
- **Environment Contexts**: Different settings for production, deploy previews, and branch deploys

### _redirects File

- Backup SPA routing configuration
- Can be customized for API proxying or URL redirects

## Troubleshooting

### Common Issues

1. **Build Fails**:
   - Check Node.js version (should be 18+)
   - Verify all dependencies are in package.json
   - Check build logs in Netlify dashboard

2. **Routing Issues**:
   - Ensure `_redirects` file is in the `public` folder
   - Check netlify.toml redirect configuration

3. **Environment Variables**:
   - Make sure all required env vars are set in Netlify dashboard
   - Prefix client-side variables with `VITE_`

4. **Large Bundle Size Warning**:
   - The build shows chunks larger than 500KB
   - Consider code splitting for better performance
   - This doesn't prevent deployment but may affect loading times

### Performance Optimization

To improve performance:

1. **Code Splitting**: Implement dynamic imports for large components
2. **Image Optimization**: Use Netlify's image optimization features
3. **CDN**: Netlify automatically provides global CDN

## Continuous Deployment

Once connected to GitHub:
- Every push to the main branch triggers a new deployment
- Pull requests create deploy previews
- Branch deployments available for feature branches

## Support

For deployment issues:
- Check [Netlify Documentation](https://docs.netlify.com/)
- Review build logs in Netlify dashboard
- Check GitHub repository settings for webhook configuration

## Project-Specific Notes

- This is a React + Vite + TypeScript application
- Uses Supabase for backend services
- Includes Tailwind CSS for styling
- Configured with React Router for client-side routing
- Security headers and caching optimized for production

---

**Ready to deploy!** Your Watawoto Marketplace is now configured for seamless Netlify deployment with GitHub integration.