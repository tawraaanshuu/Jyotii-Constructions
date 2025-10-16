# Jyotii Constructions Website

A modern, professional website for Jyotii Constructions - a construction and interior design company.

## Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Beautiful animations and smooth scrolling
- **Service Showcase**: Detailed sections for all services
- **Project Portfolio**: Filterable project gallery
- **Contact Form**: Easy way for clients to get in touch
- **Statistics Counter**: Animated numbers showing company achievements
- **SEO Friendly**: Optimized for search engines

## Services Highlighted

- Construction (Residential & Commercial)
- Interior Designing
- Waterproofing
- Wooden Work
- Collaboration
- Finishing Works

## How to Use

### 1. Opening the Website

Simply double-click the `index.html` file to open the website in your default browser.

### 2. Adding Your Photos

The website currently uses placeholder images from Unsplash. To add your own photos:

#### Hero Section (Main Banner):
1. Find this line in `index.html` (around line 32):
   ```css
   background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), 
               url('https://images.unsplash.com/photo-1503387762-592deb58ef4e?w=1600') center/cover;
   ```
2. Replace the URL with your image path: `url('images/your-hero-image.jpg')`

#### About Section Image:
1. Find this line in `index.html` (around line 61):
   ```html
   <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?w=800" alt="Construction site">
   ```
2. Replace with: `<img src="images/about-image.jpg" alt="Construction site">`

#### Project Images:
Find the project cards (around lines 220-291) and replace each image URL:
```html
<img src="images/project1.jpg" alt="Project Name">
```

### 3. Updating Contact Information

In `index.html`, locate the Contact section (around line 375) and update:

```html
<!-- Address -->
<p>Your Address Here<br>City, State - PIN Code</p>

<!-- Phone -->
<p>+91 XXXXX XXXXX<br>+91 XXXXX XXXXX</p>

<!-- Email -->
<p>info@jyotiiconstructions.com<br>contact@jyotiiconstructions.com</p>
```

### 4. Organizing Your Images

1. Create a folder named `images` in the same directory as `index.html`
2. Add your photos to this folder
3. Recommended image sizes:
   - **Hero image**: 1920x1080px (landscape)
   - **About section**: 800x600px
   - **Project images**: 800x600px
   - **Service images**: 600x400px (if adding custom images)

### 5. Connecting Social Media

In `index.html`, find the social links section (around line 405) and update the `#` with your actual social media URLs:

```html
<a href="https://facebook.com/yourpage" class="social-link"><i class="fab fa-facebook-f"></i></a>
<a href="https://instagram.com/yourpage" class="social-link"><i class="fab fa-instagram"></i></a>
<a href="https://linkedin.com/company/yourpage" class="social-link"><i class="fab fa-linkedin-in"></i></a>
<a href="https://twitter.com/yourpage" class="social-link"><i class="fab fa-twitter"></i></a>
```

## Customization

### Changing Colors

Edit `styles.css` file and modify the color variables at the top:

```css
:root {
    --primary-color: #d4a03e;  /* Gold color */
    --secondary-color: #1a1a1a;  /* Dark color */
    --accent-color: #c89030;  /* Accent gold */
    /* ... */
}
```

### Adding More Projects

Copy a project card block in `index.html` and modify:

```html
<div class="project-card" data-category="construction residential">
    <div class="project-image">
        <img src="images/your-project.jpg" alt="Project Name">
        <div class="project-overlay">
            <h3>Your Project Name</h3>
            <p>Project description</p>
            <button class="view-btn">View Details</button>
        </div>
    </div>
</div>
```

Categories available: `construction`, `interior`, `residential`, `commercial`

### Updating Statistics

In `index.html`, find the stats section (around line 308) and update the numbers:

```html
<div class="stat-number" data-target="150">0</div>
<!-- Change 150 to your actual number -->
```

## Making the Contact Form Work

The contact form currently shows an alert. To make it send emails:

### Option 1: Using FormSpree (Free & Easy)
1. Go to [formspree.io](https://formspree.io)
2. Create a free account
3. Get your form endpoint
4. In `index.html`, update the form tag:
   ```html
   <form class="contact-form" id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

### Option 2: Using EmailJS (Free)
1. Sign up at [emailjs.com](https://www.emailjs.com)
2. Follow their JavaScript integration guide
3. Update the form submission code in `script.js`

### Option 3: Server-side (Advanced)
Set up a backend server (PHP, Node.js, etc.) to handle form submissions and send emails.

## Deployment Options

### Option 1: GitHub Pages (Free)
1. Create a GitHub account at [github.com](https://github.com)
2. Create a new repository
3. Upload all files (`index.html`, `styles.css`, `script.js`, and `images` folder)
4. Go to Settings → Pages
5. Select the main branch and save
6. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 2: Netlify (Free, Recommended)
1. Go to [netlify.com](https://www.netlify.com)
2. Sign up for free
3. Drag and drop your website folder
4. Get your free URL (e.g., `yoursite.netlify.app`)
5. Optional: Connect a custom domain

### Option 3: Vercel (Free)
1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. Import your project
4. Deploy with one click

### Option 4: Traditional Web Hosting
Upload files to any web hosting service (Hostinger, Bluehost, GoDaddy, etc.) using FTP:
1. Get hosting + domain
2. Use FTP client (FileZilla) to upload files
3. Your site will be live at your domain

## File Structure

```
jyotii-constructions/
│
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
├── README.md           # This file
└── images/             # Create this folder for your images
    ├── hero-bg.jpg
    ├── about.jpg
    ├── project1.jpg
    ├── project2.jpg
    └── ...
```

## Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## Support & Maintenance

### Common Issues

**Issue**: Images not showing
- **Solution**: Check file paths and ensure images are in the correct folder

**Issue**: Website looks broken on mobile
- **Solution**: Clear browser cache and reload

**Issue**: Contact form not working
- **Solution**: Check console for errors and ensure form integration is set up

### Future Enhancements

Consider adding:
- Blog section for construction tips
- Client testimonials
- Video gallery
- WhatsApp integration
- Google Maps location
- Multi-language support
- Dark mode toggle

## Technical Details

- **Framework**: Pure HTML5, CSS3, JavaScript (no frameworks required)
- **Icons**: Font Awesome 6.4.0
- **Fonts**: System fonts (Segoe UI)
- **No dependencies**: Works without npm or build tools
- **Performance**: Fast loading, optimized images recommended

## Credits

- **Design & Development**: Custom built for Jyotii Constructions
- **Icons**: Font Awesome
- **Placeholder Images**: Unsplash (replace with your own)

## License

This website is created for Jyotii Constructions. All rights reserved.

---

**Need Help?**
If you need assistance with customization or have questions, feel free to reach out!

**Last Updated**: October 2025

