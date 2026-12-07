# Thinoliyan Manoj — Personal Data Analyst Portfolio

A responsive, light-theme personal portfolio built with HTML, CSS and vanilla JavaScript.

## Included
- Responsive homepage and mobile navigation
- About, areas of expertise, technical toolkit, projects, research, education and contact sections
- Four separate project case-study pages
- Subtle reveal animations and restrained 3D-style hero card
- Resume download placeholder
- Contact form markup ready for Formspree configuration
- LinkedIn and GitHub links already connected

## Folder structure
```text
thinoliyan-portfolio/
├── index.html
├── projects/
│   ├── healthcare-analytics.html
│   ├── hospital-readmission.html
│   ├── commercial-analytics.html
│   └── readmission-prediction.html
├── css/
│   ├── style.css
│   └── project.css
├── js/
│   └── script.js
└── assets/
    ├── icons/favicon.svg
    ├── images/
    ├── screenshots/
    └── resume.pdf   (add your own PDF)
```

## Before publishing

### 1. Add your resume
Place your final PDF at:
`assets/resume.pdf`

The homepage already links to this path.

### 2. Add your project screenshots
Put your real screenshots in `assets/screenshots/`. Suggested names:
- `healthcare-dashboard.png`
- `readmission-dashboard.png`
- `commercial-dashboard.png`
- `readmission-python.png`

Then replace each `ADD PROJECT SCREENSHOT` placeholder in `index.html` with an image, for example:
```html
<a class="project-image" href="projects/healthcare-analytics.html">
  <img src="assets/screenshots/healthcare-dashboard.png" alt="Healthcare analytics Power BI dashboard">
</a>
```
For case-study pages, replace the image-placeholder blocks with your actual screenshots. Use descriptive alt text and remove any sensitive or identifying patient information.

### 3. Configure the contact form
The contact form uses Formspree as a simple form backend.
1. Create a form at https://formspree.io/
2. Copy the form ID they provide.
3. In `index.html`, replace `YOUR_FORMSPREE_FORM_ID` in the form action URL with your actual ID.
4. Submit a test message after publishing and confirm it reaches your email.

Until this is configured, the form intentionally displays a setup message instead of pretending to send.

### 4. Social accounts
LinkedIn and GitHub are already linked. Add Facebook, Instagram or X only if you want those profiles public and have the correct profile URLs.

### 5. Preview locally
You can open `index.html` directly in a browser. For a local development server, open the folder in VS Code and use the Live Server extension.

### 6. Publish
You can host this static website using GitHub Pages or Netlify. Upload the complete folder/repository and follow the host's deployment instructions.

## Design notes
- Palette: white, soft green, forest green, charcoal and muted grey.
- Typography: Manrope headings and DM Sans body.
- Animations: subtle scroll reveals and gentle floating accents; respects reduced-motion preferences.
- No fake skill percentages, invented experience, or fabricated project metrics.

## Accuracy reminder
Check every project description, metric, status, course and link before publishing. Keep the 11.16% hospital readmission figure described as an encounter-level rate. Label synthetic/public datasets accurately. Do not describe exploratory analysis as a validated prediction model.
