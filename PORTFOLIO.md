# Personal Portfolio Website

A modern, fully responsive personal portfolio website built with HTML, CSS, and JavaScript.

## 🚀 Features

- **Responsive Design**: Looks great on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Fast Loading**: Lightweight and optimized for performance
- **Smooth Scrolling**: Smooth navigation between sections
- **Contact Form**: Ready-to-use contact form
- **SEO Friendly**: Proper HTML structure and meta tags
- **No Dependencies**: Pure HTML, CSS, and JavaScript

## 📁 File Structure

```
portfolio/
├── index.html      # Main HTML file
├── style.css       # Styling
├── script.js       # JavaScript functionality
└── PORTFOLIO.md    # Documentation
```

## 🎨 Sections

1. **Navigation Bar** - Sticky navigation with smooth scrolling
2. **Hero Section** - Eye-catching introduction with call-to-action buttons
3. **About** - Personal introduction and background
4. **Skills** - Organized skills by category (Frontend, Backend, Tools, Databases)
5. **Projects** - Featured project cards with links
6. **Contact** - Multiple contact methods and contact form
7. **Footer** - Copyright and credits

## 🛠️ Customization

### Update Your Information

1. **Edit `index.html`**:
   - Change your name, email, and social media links
   - Update project titles, descriptions, and links
   - Modify the about section
   - Update skills and technologies

2. **Edit Colors in `style.css`**:
   ```css
   :root {
       --primary-color: #6366f1;
       --secondary-color: #8b5cf6;
       --accent-color: #ec4899;
       /* ... other colors ... */
   }
   ```

3. **Update Contact Form** in `script.js`:
   - Configure form submission to your backend or email service
   - Currently logs to console (demo mode)

### Project Links

Update the project links in `script.js`:
```javascript
projectLinks.forEach((link, index) => {
    if (index % 2 === 0) {
        link.href = 'https://github.com/your-username'; // Your GitHub
    } else {
        link.href = 'https://your-project-url.com'; // Your project URL
    }
});
```

## 🚀 Deployment

### GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings** → **Pages**
3. Select **main** branch as source
4. Your portfolio will be live at `https://yourusername.github.io/portfolio`

### Other Hosting Options

- **Vercel**: Drag and drop your folder
- **Netlify**: Connect your GitHub repository
- **Heroku**: Deploy with a simple git push
- **Traditional Hosting**: Upload files via FTP

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## 🎯 Features to Add

Consider enhancing your portfolio with:

- [ ] Dark mode toggle
- [ ] Blog section
- [ ] Resume/CV download
- [ ] Testimonials section
- [ ] Skills progress bars
- [ ] Filter for projects by technology
- [ ] Email integration
- [ ] Social media integration
- [ ] Analytics tracking
- [ ] Back-to-top button

## 🔒 Performance Tips

- Compress images before uploading
- Minimize CSS and JavaScript for production
- Use lazy loading for images
- Enable gzip compression on your server
- Use a CDN for faster delivery

## 📞 Contact Form Setup

To make the contact form functional, consider using:

- **Formspree**: Free form backend service
- **EmailJS**: Send emails directly from JavaScript
- **Basin**: Simple form backend
- **Your own server**: Node.js, Python, or other backend

## 📄 License

This portfolio template is free to use and modify. Feel free to customize it for your needs!

## 💡 Tips

1. Keep your portfolio updated with latest projects
2. Use high-quality screenshots for project previews
3. Keep descriptions concise and impactful
4. Use professional language and tone
5. Test on multiple devices and browsers
6. Regularly check links to ensure they work

---

**Made with ❤️ by Shreyas Patwal**

Feel free to reach out for collaborations and opportunities!
