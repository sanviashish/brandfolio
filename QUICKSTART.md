# 📖 Quick Start Guide

Welcome to your BrandFolio Portfolio! Here's everything you need to get started.

---

## 🚀 Quick Setup (5 minutes)

### Step 1: Open Your Portfolio
Simply open `index.html` in your web browser. That's it! No installation needed.

```bash
# On Windows
start index.html

# On Mac
open index.html

# On Linux
xdg-open index.html
```

### Step 2: Explore All Features

**Navigation:**
- Smooth scroll through sections
- Click hamburger menu on mobile
- Toggle dark/light theme in top-right

**Sections:**
- **Home** - Hero introduction
- **About** - Your background and passion
- **Skills** - Technical proficiencies
- **Projects** - Your portfolio work
- **Experience** - Internships and education
- **Contact** - Get in touch

---

## 🎨 Customization Guide

### Update Your Information

#### 1. **Hero Section**
Edit `index.html`, find the hero section:
```html
<h1 class="hero-title">Hi, I'm <span class="highlight">Sanvi Ashish</span></h1>
```
Change "Sanvi Ashish" to your name.

#### 2. **Add Your Projects**
In the projects section, add more project cards:
```html
<div class="project-card">
    <div class="project-header">
        <div class="project-icon">
            <i class="fas fa-YOUR-ICON"></i>
        </div>
    </div>
    <h3 class="project-title">Your Project Name</h3>
    <p class="project-description">Project description</p>
    <div class="project-tags">
        <span class="tag">Tech1</span>
        <span class="tag">Tech2</span>
    </div>
```

#### 3. **Update Skills**
Add or modify skill categories with proficiency bars.

#### 4. **Add Your Photo**
Create an `assets/` folder and add your profile image.

### Change Color Scheme

Edit `css/style.css`:
```css
:root {
    --primary-color: #6366f1;    /* Main color */
    --secondary-color: #ec4899;  /* Accent color */
}
```

Try these popular combinations:
- **Modern Purple:** `#6366f1` & `#ec4899`
- **Ocean Blue:** `#0ea5e9` & `#06b6d4`
- **Green Nature:** `#10b981` & `#14b8a6`
- **Sunset Orange:** `#f97316` & `#ef4444`

---

## 📱 Mobile Testing

### View on Different Devices

1. **Chrome DevTools:**
   - Press `F12` to open DevTools
   - Click device toggle icon (top-left)
   - Select different device sizes

2. **Test Responsive Behavior:**
   - Hamburger menu appears at 768px
   - Resize browser to test

3. **Test Dark Mode:**
   - Click moon icon in navigation
   - Preference saves to browser

---

## 📤 Deploy Your Portfolio

### Option 1: GitHub Pages (Free)

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial portfolio commit"

# Rename branch to main
git branch -M main

# Add remote repository (replace with your username)
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git

# Push to GitHub
git push -u origin main
```

Then in GitHub repository settings:
1. Go to Settings → Pages
2. Select `main` branch
3. Your portfolio will be at: `https://YOUR-USERNAME.github.io/portfolio`

### Option 2: Netlify (Simplest)

1. Visit [Netlify](https://app.netlify.com)
2. Click "Add new site"
3. Drag and drop your portfolio folder
4. Done! Your site is live

### Option 3: Vercel

```bash
npm install -g vercel
cd your-portfolio-folder
vercel
```

---

## ✨ Advanced Customization

### Add Blog Section

Add this in your HTML:
```html
<section class="blog" id="blog">
    <div class="container">
        <h2 class="section-title">Blog</h2>
        <!-- Add blog posts here -->
    </div>
</section>
```

### Add Animations Library

Include AOS (Animate On Scroll):
```html
<link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>

<script>
    AOS.init({
        duration: 1000,
        easing: 'ease-in-out'
    });
</script>
```

### Add Contact Form Backend

Use Netlify Forms:
```html
<form name="contact" method="POST" netlify>
    <input type="text" name="name" required>
    <input type="email" name="email" required>
    <textarea name="message" required></textarea>
    <button type="submit">Send</button>
</form>
```

---

## 🔍 File Structure

```
📁 brandfolio/
├── 📄 index.html              # Main HTML file
├── 📄 README.md               # Project documentation
├── 📄 QUICKSTART.md           # This file
├── 📄 Copilot_Prompt.md       # Copilot building prompts
├── 📄 .gitignore              # Git configuration
├── 📁 css/
│   └── 📄 style.css           # All styling + dark mode
├── 📁 js/
│   └── 📄 script.js           # Interactivity
└── 📁 assets/                 # Images, PDFs, etc.
    ├── profile.jpg
    ├── project1.png
    └── ...
```

---

## 🐛 Troubleshooting

### Hamburger Menu Not Working
- Ensure `js/script.js` is properly linked in HTML
- Check browser console for errors (F12)

### Dark Mode Not Saving
- Browser might be blocking localStorage
- Try disabling privacy extensions

### Images Not Showing
1. Make sure images are in `assets/` folder
2. Use correct relative paths: `assets/image.png`
3. Check file permissions

### Form Not Working
- Currently opens your default email client
- For backend integration, check Netlify Forms section

---

## 📊 Performance Tips

1. **Optimize Images:**
   - Use PNG for graphics, JPG for photos
   - Compress images before uploading
   - Use tools like TinyPNG or ImageOptim

2. **Browser Caching:**
   - Add cache headers when deploying
   - Netlify handles this automatically

3. **Lazy Loading:**
   - Already implemented for images with `data-src` attribute
   - Add this to images: `data-src="image.png"` instead of `src`

---

## 🎯 Next Steps

1. ✅ **Test locally** - Open in browser, check all links
2. ✅ **Customize content** - Update with your info
3. ✅ **Add projects** - Include your best work
4. ✅ **Update skills** - Add your technologies
5. ✅ **Deploy** - Choose GitHub Pages or Netlify
6. ✅ **Share** - Send link to recruiters and colleagues

---

## 📞 Support Resources

- **MDN Web Docs:** https://developer.mozilla.org/
- **CSS-Tricks:** https://css-tricks.com/
- **Stack Overflow:** https://stackoverflow.com/
- **Web.dev:** https://web.dev/

---

## 🎓 Learn More with Copilot

Check `Copilot_Prompt.md` for 31 step-by-step prompts to:
- Enhance your portfolio further
- Add new features
- Improve styling and animations
- Deploy and optimize

---

## ❤️ Tips for Success

1. **Keep it Updated** - Add projects regularly
2. **Showcase Your Best Work** - Quality > Quantity
3. **Tell Your Story** - Make it personal
4. **Mobile First** - Test on phones
5. **Fast Loading** - Optimize images
6. **Easy Contact** - Make it simple to reach you

---

## 🚀 You're Ready!

Your portfolio is ready to showcase your amazing work. Now:

1. Open `index.html` in your browser
2. Test all features
3. Customize with your content
4. Deploy to the world
5. Share with everyone!

**Good luck with your portfolio journey! 🎉**

---

*Questions? Check the README.md or Copilot_Prompt.md for more guidance.*
