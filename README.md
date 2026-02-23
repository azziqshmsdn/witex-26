# WITEX 2026 - Static Website

This is the static HTML/CSS/JavaScript version of the WITEX 2026 website, ready for deployment on any static hosting service.

## File Structure

```
witex-26/
├── index.html              # Main HTML file
├── assets/                 # Compiled CSS and JavaScript
│   ├── index-*.css        # Stylesheet
│   └── index-*.js          # JavaScript bundle
├── images/                 # All image assets
│   ├── Landing-*.webp     # Landing page images
│   ├── *.png              # Logo files (WITEX, MATA, WCAF, WITA)
│   └── WITEX-Icon.webp    # Website favicon
└── README.md               # Project documentation
```

## Deployment

This static website can be deployed to any hosting service that supports static files:

- **GitHub Pages**
- **Netlify**
- **Vercel**
- **AWS S3 + CloudFront**
- **Any traditional web hosting** (cPanel, FTP, etc.)

## Upload Instructions

1. Upload all files and folders to your web server's root directory (usually `public_html`, `www`, or `htdocs`)
2. Ensure the file structure is maintained (assets folder, images, etc.)
3. The website should be accessible at your domain

## Notes

- All paths are absolute (starting with `/`), so the site should work from the root directory
- The site is fully responsive and works on all devices
- No server-side configuration is required
- All assets are optimized and ready for production

## Features

- Responsive design
- Countdown timer to event date
- Smooth scrolling navigation
- Mobile-friendly menu
- All logos and images included

