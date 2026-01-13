# 🚀 Quick Deployment Guide for Beginners

## Easiest Options (No Coding Required!)

### 🥇 **Vercel** - Recommended! (2 minutes)
1. Visit: https://vercel.com
2. Click "Sign Up" (use GitHub, Google, or Email - all free)
3. Click "Add New" → "Project"
4. Drag your entire `soft-focus-website` folder onto the page
5. Click "Deploy"
6. **Done!** You'll get a URL like `your-site.vercel.app`

**Why it's great:** 
- ✅ Free forever
- ✅ No limits (for personal projects)
- ✅ Super fast
- ✅ Works exactly like Netlify

---

### 🥈 **GitHub Pages** - Best for Learning (5 minutes)

**Step 1: Create GitHub Account**
- Go to https://github.com
- Sign up (it's free!)

**Step 2: Create Repository**
1. Click the "+" icon (top right) → "New repository"
2. Name it: `soft-focus` (or anything you want)
3. Make it **Public**
4. Click "Create repository"

**Step 3: Upload Files**
1. On your new repository page, click "uploading an existing file"
2. Drag ALL files from `soft-focus-website` folder:
   - index.html
   - styles.css
   - script.js
   - netlify.toml (optional)
   - README.md (optional)
3. Scroll down, type a message like "Initial commit"
4. Click "Commit changes"

**Step 4: Enable Pages**
1. Click "Settings" (top menu)
2. Click "Pages" (left sidebar)
3. Under "Source", select "main" branch
4. Click "Save"
5. Wait 1-2 minutes
6. Your site will be at: `yourusername.github.io/soft-focus`

---

### 🥉 **Surge.sh** - Command Line (3 minutes)

**Step 1: Install Node.js** (if you don't have it)
- Download from: https://nodejs.org (choose LTS version)
- Install it (just click through the installer)

**Step 2: Open Terminal**
- On Mac: Press `Cmd + Space`, type "Terminal", press Enter

**Step 3: Install Surge**
```bash
npm install -g surge
```

**Step 4: Deploy**
```bash
cd /Users/Iliya/soft-focus-website
surge
```

**Step 5: Follow Prompts**
- When asked for email: enter your email
- When asked for password: create one
- When asked for project: press Enter (uses current folder)
- When asked for domain: type something like `my-soft-focus` (or press Enter for random name)

**Done!** You'll get a URL like `my-soft-focus.surge.sh`

---

## Which Should You Choose?

- **Never used GitHub?** → Use **Vercel** (easiest!)
- **Want to learn GitHub?** → Use **GitHub Pages**
- **Comfortable with Terminal?** → Use **Surge.sh**

All are **100% FREE** and have no limits for personal projects!

---

## Need Help?

If you get stuck:
1. **Vercel**: Check their docs at https://vercel.com/docs
2. **GitHub Pages**: Check https://pages.github.com
3. **Surge**: Check https://surge.sh/help
