# VASU MURAL DESIGNS - Deployment Guide

## 🚀 Deploy to GitHub Pages (Free & Easy)

### Step 1: Create GitHub Repository
1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon → "New repository"
3. Repository name: `vasu-mural-designs` (or your choice)
4. Description: "Traditional Mural Art Portfolio Website"
5. Make it **Public** (required for free GitHub Pages)
6. **Don't** initialize with README (we already have one)
7. Click "Create repository"

### Step 2: Connect Local Repository to GitHub
Run these commands in your terminal:

```bash
# Add GitHub as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/vasu-mural-designs.git

# Push your code to GitHub
git push -u origin master
```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" section
4. Under "Source", select "Deploy from a branch"
5. Select "master" branch and "/ (root)" folder
6. Click "Save"

### Step 4: Your Website is Live!
- Wait 2-3 minutes for deployment
- Your site will be available at: `https://YOUR_USERNAME.github.io/vasu-mural-designs/`

---

## 🌐 Alternative Deployment Options

### Option 2: Netlify (Recommended for Custom Domain)
1. Go to [Netlify.com](https://netlify.com)
2. Sign up/Sign in with GitHub
3. Click "Add new site" → "Import an existing project"
4. Connect your GitHub repository
5. Deploy settings: Build command: (leave empty), Publish directory: (leave empty)
6. Click "Deploy site"
7. Your site gets a free `.netlify.app` URL

### Option 3: Vercel
1. Go to [Vercel.com](https://vercel.com)
2. Sign up/Sign in with GitHub
3. Click "New Project"
4. Import your GitHub repository
5. Configure: Framework preset: "Other", Root directory: "./"
6. Click "Deploy"

---

## 📝 Important Notes

### Image Optimization
Your images are quite large. Consider optimizing them for web:
- Use tools like TinyPNG or ImageOptim
- Resize to max 1200px width
- Convert to WebP format for better performance

### Custom Domain (Optional)
- **GitHub Pages**: Add `CNAME` file with your domain
- **Netlify/Vercel**: Use their custom domain settings

### SEO & Analytics
Consider adding:
- Meta tags for better SEO
- Google Analytics
- Social media meta tags

### Maintenance
- Update content regularly
- Test on mobile devices
- Monitor loading speed

---

## 🔧 Quick Commands Reference

```bash
# Check git status
git status

# Add new changes
git add .

# Commit changes
git commit -m "Your message here"

# Push to GitHub
git push

# Check deployment status on GitHub Pages
# Go to repository → Settings → Pages
```

---

## 📞 Need Help?
If you encounter any issues:
1. Check the browser console for errors
2. Verify all files are committed and pushed
3. Make sure images are in the correct folder
4. Test locally first: `python -m http.server 8000`

Your traditional mural art website is ready to shine online! 🎨✨