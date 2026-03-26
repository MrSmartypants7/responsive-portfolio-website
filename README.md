# Responsive Portfolio Website

A modern, responsive portfolio website built with HTML, CSS (SCSS), and JavaScript. Features smooth animations, interactive elements, and a sleek design showcasing projects and certifications.

## ✨ Features

- **Responsive Design** - Fully responsive layout that works on all devices
- **Smooth Animations** - ScrollReveal animations for engaging user experience
- **Multiple Sections**:
  - Hero/Home section with profile
  - About Me section
  - Projects showcase
  - Services section
  - Certifications (AWS credentials)
  - Contact form integration
  - Footer with links
- **Modern UI** - Clean, professional design with custom styling
- **Mobile Navigation** - Responsive navigation menu for all screen sizes

## 📁 Project Structure

```
responsive-portfolio-website-rian/
├── index.html                 # Main HTML file
├── assets/
│   ├── css/
│   │   └── styles.css        # Compiled CSS
│   ├── scss/                 # SCSS source files
│   │   ├── config/           # Variables and configuration
│   │   ├── components/       # Component-specific styles
│   │   ├── layout/           # Layout styles
│   │   ├── theme/            # Theme customization
│   │   ├── base/             # Base styles
│   │   └── styles.scss       # Main SCSS entry point
│   ├── js/
│   │   ├── main.js          # Main JavaScript file
│   │   └── scrollreveal.min.js # ScrollReveal library
│   └── img/                  # Images and assets
│       ├── home-perfil.jpg
│       ├── about-perfil.jpg
│       ├── project-*.png/jpg # Project images
│       ├── aws-*.png         # AWS certification badges
│       └── *.svg             # SVG graphics
└── README.md                 # This file
```

## 🎨 Customization

### Change Personal Information
Edit `index.html` to update:
- Your name and title
- About section content
- Project details and links
- Contact information
- Social media links

### Styling
- **Colors & Fonts**: Modify `assets/scss/config/_variables.scss`
- **Component Styles**: Edit specific files in `assets/scss/components/`
- **Responsive Breakpoints**: Check `assets/scss/components/_breakpoints.scss`

### Add Projects
Add new project sections in the projects HTML with corresponding images in `assets/img/`

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **SCSS** - Advanced CSS with variables and nesting
- **JavaScript** - Interactivity and animations
- **ScrollReveal** - Scroll-based animations
- **RemixIcon** - Icon library

## 📦 Dependencies

- RemixIcon (CDN) - Icon library
- ScrollReveal - Scroll animation library

## 🚀 Deployment

### GitHub Pages
1. Push code to GitHub
2. Go to Settings → Pages
3. Select main branch as source
4. Your site will be live at `https://username.github.io/repository-name`

### Alternative Hosting
- Netlify
- Vercel
- AWS S3 + CloudFront
- Any static hosting service

## 💌 Contact Form Integration

The contact form supports EmailJS integration. To enable:
1. Sign up at [EmailJS](https://www.emailjs.com/)
2. Update the EmailJS credentials in `assets/js/main.js`
3. Refer to the PROJECT INSTRUCTIONS folder for detailed setup

## 📋 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

---

**Last Updated**: 2026  
**Author**: Sriharsha Vemuri
