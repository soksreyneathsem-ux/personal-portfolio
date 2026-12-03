# Sem Soksreyneath — IT Portfolio

A responsive, beginner-friendly portfolio built with semantic HTML, CSS, and vanilla JavaScript. It presents Neath's education, experience, skills, projects, and achievements without inventing private details or unavailable links.

## Features

- Responsive layout for desktop, tablet, and mobile
- Sticky navigation with mobile menu and active-section highlighting
- Light/dark theme with local storage persistence
- Scroll reveal animation with reduced-motion support
- Accessible project detail modal with keyboard controls
- Back-to-top button, dynamic copyright year, and safe placeholders

## Run locally

Open `index.html` directly in a browser, or use VS Code's Live Server extension. No build step or package installation is required.

## Personalizing the site

- Profile picture: replace the CSS placeholder in the hero with an image inside `assets/images/profile/`, then update the profile markup in `index.html`.
- CV: add your PDF to `assets/documents/` and replace the empty CV link in `index.html` with `assets/documents/your-cv.pdf`.
- Contact details: update the email, GitHub, and LinkedIn placeholders in the contact and footer sections. Keep unavailable links hidden or disabled until real URLs exist.
- Project screenshots: add images to `assets/images/projects/` and replace each project visual placeholder with an image.
- Certificates: add images to `assets/images/certificates/` and replace the certificate placeholders in the achievements section.
- Project links: add GitHub or live-demo buttons only when real URLs are available.

## Deploy

### GitHub Pages

Push the repository to GitHub, open **Settings → Pages**, choose the main branch and root folder, then save.

### Vercel

Import the GitHub repository into Vercel. Select the project root, leave the framework preset empty, and deploy. No build command is needed.

## Folder structure

`index.html` contains page content; `css/style.css` contains the design system and responsive rules; `js/script.js` contains interactions; `assets/` stores future profile, project, certificate, and document files.
