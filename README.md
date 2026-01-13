# Soft Focus Website

A beautiful, dreamy webpage with a retro aesthetic featuring soft gradients, starburst effects, and a soft focus theme.

## Features

- Gradient background (pink to peachy orange)
- Animated starburst decorations
- Interactive buttons with ripple effects
- Responsive design
- Parallax effects on mouse movement
- Film grain texture overlay

## 🚀 Easy Deployment Options (All FREE!)

### ⭐ Option 1: Vercel (EASIEST - Just Drag & Drop!)
1. Go to [vercel.com](https://vercel.com)
2. Sign up (free) with GitHub, Google, or Email
3. Click "Add New" → "Project"
4. Drag and drop your `soft-focus-website` folder
5. Done! Your site is live in seconds! ✨

### ⭐ Option 2: GitHub Pages (Great for Beginners)
1. Create a GitHub account at [github.com](https://github.com)
2. Create a new repository (click the "+" icon)
3. Name it anything (e.g., "soft-focus")
4. Upload all files from `soft-focus-website` folder
5. Go to Settings → Pages
6. Under "Source", select "main" branch
7. Click Save - Your site will be at `yourusername.github.io/repository-name`

**Quick Upload via GitHub:**
- Click "uploading an existing file"
- Drag all files (index.html, styles.css, script.js, etc.)
- Click "Commit changes"

### ⭐ Option 3: Surge.sh (Super Simple Command Line)
1. Open Terminal
2. Install Surge (one time):
   ```bash
   npm install -g surge
   ```
3. Navigate to your folder:
   ```bash
   cd /Users/Iliya/soft-focus-website
   ```
4. Deploy:
   ```bash
   surge
   ```
5. Follow prompts (create free account when asked)
6. Done! You'll get a URL like `your-site-name.surge.sh`

### Option 4: Cloudflare Pages
1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Sign up (free)
3. Click "Create a project"
4. Drag and drop your `soft-focus-website` folder
5. Your site is live!

### Option 5: Netlify (If limits reset)
1. Zip the entire `soft-focus-website` folder
2. Go to [Netlify Drop](https://app.netlify.com/drop)
3. Drag and drop the zip file

## Local Development

Simply open `index.html` in a web browser, or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Files Structure

```
soft-focus-website/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # Interactive functionality
├── netlify.toml    # Netlify configuration
└── README.md       # This file
```

## Customization

- Modify colors in `styles.css` (look for gradient values)
- Adjust star positions in the `.star-*` classes
- Change button text in `index.html`
- Add your own image by replacing the `.blurred-image` background
