# 🚀 Rohith Avula - Portfolio Website

A modern, responsive portfolio website showcasing my skills as a Full-Stack Developer & AI Engineer.

## ✨ Features

### 🎨 Design & UX
- **Modern Design**: Clean, professional interface with gradient themes
- **Responsive Layout**: Optimized for all devices (mobile, tablet, desktop)
- **Smooth Animations**: Engaging scroll animations and hover effects
- **Loading Screen**: Professional loading animation
- **Dark Mode Ready**: Automatic theme detection support

### 🚀 Performance
- **Fast Loading**: Optimized images and lazy loading
- **Smooth Scrolling**: Throttled scroll handlers for 60fps performance
- **Efficient DOM**: Minimal reflows and optimized JavaScript
- **Progressive Enhancement**: Works without JavaScript

### ♿ Accessibility
- **WCAG Compliant**: Follows accessibility guidelines
- **Keyboard Navigation**: Full keyboard support
- **Screen Reader Friendly**: Proper ARIA labels and semantic HTML
- **Skip Links**: Quick navigation for assistive technologies
- **High Contrast Support**: Adapts to user preferences

### 📱 Mobile First
- **Touch Friendly**: Optimized for touch interactions
- **Responsive Images**: Adaptive image loading
- **Mobile Menu**: Collapsible navigation with smooth animations
- **Fast Mobile Performance**: Optimized for mobile networks

### 🔍 SEO Optimized
- **Meta Tags**: Comprehensive SEO meta tags
- **Open Graph**: Social media sharing optimization
- **Structured Data**: Search engine friendly markup
- **Semantic HTML**: Proper HTML5 structure

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and accessibility
- **CSS3**: Modern styling with custom properties
- **Vanilla JavaScript**: No dependencies, pure performance
- **Responsive Design**: Mobile-first approach
- **Progressive Enhancement**: Works on all browsers

## 📂 Project Structure

```
my-portfolio/
├── index.html          # Main HTML file
├── image/              # Images directory
│   └── profile.jpg.png # Profile photo
└── README.md          # This file
```

## 🚀 Features Implemented

### Navigation
- Fixed header with blur effect
- Mobile hamburger menu
- Smooth scroll to sections
- Active section highlighting

### Hero Section
- Animated typing effect
- Professional profile photo
- Call-to-action buttons
- Parallax scrolling effect

### About Section
- Skills categorization
- Interactive skill tags
- Professional description
- Animated skill cards

### Projects Section
- Project showcase cards
- Live demo links
- Technology tags
- Hover animations

### Contact Section
- Interactive contact form
- Real-time validation
- Multiple contact methods
- Social media links

### Additional Features
- Scroll-to-top button
- Loading animations
- Error handling
- Performance monitoring

## 🎯 Performance Optimizations

- **Lazy Loading**: Images load when needed
- **Throttled Scrolling**: Optimized scroll handlers
- **Efficient Animations**: GPU-accelerated transforms
- **Minimal DOM Queries**: Cached selectors
- **Intersection Observer**: Efficient scroll animations

## 🔧 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 📱 Responsive Breakpoints

- **Mobile**: < 480px
- **Tablet**: 481px - 968px
- **Desktop**: > 968px

## 🚀 Getting Started

1. Clone or download the repository
2. Open `index.html` in your browser
3. That's it! No build process required

## 🔧 Deployment & Troubleshooting

### Common 404 "Page Not Found" Issues:

#### ✅ **FIXED**: Main Issue - Portfolio shows "Page not found" error
**Root Cause**: The main file was named `portfolio.html` instead of `index.html`

**Solutions Applied**:
- ✅ Created `index.html` as the main entry point
- ✅ Added `_redirects` file for proper Netlify routing
- ✅ Added `netlify.toml` for deployment configuration
- ✅ Fixed image path inconsistencies in meta tags

#### 📁 **Current File Structure**:
```
my-portfolio/
├── index.html          # ✅ Main entry point (FIXED)
├── portfolio.html      # Backup file
├── _redirects          # ✅ Netlify redirects (ADDED)
├── netlify.toml        # ✅ Netlify config (ADDED)
├── README.md
└── image/
    ├── profile1.jpg.jpg  # ✅ Main profile image
    └── profile.jpg.png   # Alternative image
```

#### 🚀 **Deployment Steps for Netlify**:
1. **Drag & Drop**: Upload the entire `my-portfolio` folder to Netlify
2. **Or Git Deploy**: Connect your GitHub repository
3. **Build Settings**:
   - Build command: (leave empty for static site)
   - Publish directory: `.` (root directory)
4. **Custom Domain**: Configure if you have one

#### 🔍 **If Still Getting 404 Errors**:
1. **Check Deploy Logs**: Look for errors in Netlify dashboard
2. **Verify File Structure**: Ensure `index.html` is in the root
3. **Clear Cache**: Hard refresh browser (Ctrl+F5)
4. **Check Domain**: Verify custom domain DNS settings
5. **Test Direct URL**: Try accessing `/index.html` directly

#### 🖼️ **Image Issues Fixed**:
- ✅ Updated Open Graph meta tags to use consistent image paths
- ✅ All social media previews now use `image/profile1.jpg.jpg`
- ✅ Added proper alt text for accessibility

### Quick Deployment Checklist:
- [x] Main file renamed to `index.html`
- [x] Added `_redirects` for URL routing
- [x] Added `netlify.toml` for configuration
- [x] Fixed image path inconsistencies
- [x] Added proper meta tags for SEO
- [x] Verified all links work correctly

## 📧 Contact

- **Email**: avularohithreddy8@gmail.com
- **Phone**: +91-8008790864
- **LinkedIn**: [linkedin.com/in/avularohith](https://linkedin.com/in/avularohith)
- **GitHub**: [github.com/Rohith-m36](https://github.com/Rohith-m36)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Built with ❤️ by Rohith Avula**
