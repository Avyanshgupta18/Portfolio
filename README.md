# Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript featuring a sleek dark theme with light mode toggle.

## 🌟 Features

- **Modern Design**: Clean, professional layout with smooth animations
- **Dark/Light Theme**: Toggle between dark and light modes with preference saving
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Scroll-triggered animations and hover effects
- **Interactive Elements**: 3D tilt effects on project cards, typing animation
- **Performance Optimized**: Fast loading with efficient CSS and JavaScript
- **SEO Friendly**: Semantic HTML structure and meta tags
- **Contact Form**: Functional contact form with validation
- **Mobile Menu**: Hamburger menu for mobile navigation

## 🎨 Theme

The portfolio uses a modern **dark theme** as default with these key features:
- Deep black backgrounds (#0a0a0a, #111111)
- Purple gradient accents (#6366f1 to #8b5cf6)
- Clean typography using Inter font
- Subtle shadows and borders
- Smooth transitions and animations

## 🚀 Getting Started

1. **Download the files** to your desired directory
2. **Open `index.html`** in your web browser
3. **Customize the content** (see customization guide below)
4. **Deploy** to your preferred hosting platform

## 📝 Customization Guide

### Personal Information

**1. Update the HTML content in `index.html`:**

```html
<!-- Change your name -->
<span class="name">Your Name</span>

<!-- Update your title -->
<p class="hero-subtitle">Full-Stack Developer & UI/UX Designer</p>

<!-- Modify your description -->
<p class="hero-description">
    Your personal description here...
</p>

<!-- Update contact information -->
<p>your.email@example.com</p>
<p>+1 (555) 123-4567</p>
<p>Your City, Country</p>
```

**2. Add your photo:**
- Replace the placeholder in the hero section with your image:
```html
<div class="hero-image">
    <img src="your-photo.jpg" alt="Your Name">
</div>
```

**3. Update social media links:**
```html
<a href="https://github.com/yourusername" class="social-link">
<a href="https://linkedin.com/in/yourusername" class="social-link">
```

### Projects Section

**Add your projects** by modifying the project cards:

```html
<div class="project-card">
    <div class="project-image">
        <!-- Add project screenshot -->
        <img src="project-image.jpg" alt="Project Name">
        <div class="project-overlay">
            <div class="project-links">
                <a href="https://your-project-demo.com" class="project-link">
                    <i class="fas fa-external-link-alt"></i>
                </a>
                <a href="https://github.com/yourusername/project" class="project-link">
                    <i class="fab fa-github"></i>
                </a>
            </div>
        </div>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description...</p>
        <div class="project-tags">
            <span class="tag">Technology 1</span>
            <span class="tag">Technology 2</span>
        </div>
    </div>
</div>
```

### Skills Section

**Update your skills** in the about section:

```html
<div class="skill-item">
    <i class="fab fa-your-icon"></i>
    <span>Your Skill</span>
</div>
```

### Color Scheme

**To change the color scheme**, modify the CSS variables in `styles.css`:

```css
:root {
    --accent-primary: #your-color;
    --accent-secondary: #your-color;
    --gradient: linear-gradient(135deg, #color1, #color2);
}
```

### Fonts

**To change fonts**, update the Google Fonts import in `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

Then update the CSS:

```css
body {
    font-family: 'YourFont', sans-serif;
}
```

## 🛠️ Advanced Customization

### Adding New Sections

1. **Add HTML structure** in `index.html`
2. **Add navigation link** in the navbar
3. **Style the section** in `styles.css`
4. **Add JavaScript functionality** in `script.js` if needed

### Contact Form Integration

The contact form currently shows a demo notification. To make it functional:

1. **Replace the form submission logic** in `script.js`:
```javascript
// Replace this in initContactForm()
const response = await fetch('/api/contact', {
    method: 'POST',
    body: formData
});
```

2. **Popular form services:**
   - Formspree (https://formspree.io/)
   - Netlify Forms
   - EmailJS

### Performance Optimization

- **Optimize images**: Use WebP format and compress images
- **Minify CSS/JS**: Use build tools for production
- **Add lazy loading**: For images and content below the fold

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📦 File Structure

```
Portfolio Website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## 🚀 Deployment

### GitHub Pages
1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select source branch (usually main)
4. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify
1. Drag and drop your folder to Netlify
2. Or connect your GitHub repository
3. Your site will be live with a custom URL

### Vercel
1. Import your GitHub repository
2. Deploy with zero configuration
3. Get automatic deployments on every push

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🆘 Support

If you need help customizing your portfolio:

1. Check the code comments for guidance
2. Refer to this README for common customizations
3. Search online for specific CSS/JavaScript questions
4. Consider hiring a developer for complex modifications

---

**Enjoy your new portfolio website!** 🎉

Remember to:
- ✅ Update all placeholder content
- ✅ Add your real projects and information  
- ✅ Test on different devices and browsers
- ✅ Optimize images for web
- ✅ Set up analytics (Google Analytics, etc.)
- ✅ Add your custom domain if desired 