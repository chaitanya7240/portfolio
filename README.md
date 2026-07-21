# Portfolio — Sanka Dimpu Sri Chaitanya

This repository contains a single-file portfolio site for Sanka Dimpu Sri Chaitanya. It showcases an entry-level full-stack developer profile with sections for About, Skills, Projects, Certifications, and Education.

Files
- `portfolio.html` — The complete HTML/CSS/JS portfolio page (single-file site).
- `README.md` — This file.

How to view locally
1. Clone the repository:
   git clone https://github.com/chaitanya7240/portfolio.git
2. Open `portfolio.html` in your browser, or serve the folder with a small HTTP server:
   - Python 3: `python -m http.server 8000` and open `http://localhost:8000/portfolio.html`
   - Node (http-server): `npx http-server` and open the provided URL.

Notes & customization
- Resume download button: The `Download Resume` button currently shows an alert (see the script at the bottom of `portfolio.html`). Replace the alert handler by setting `window.location.href` to a hosted resume PDF URL or update the anchor to a direct link.
- Links: Update the social and project links in `portfolio.html` to point to your live demos and repositories.
- Deployment: You can publish this site using GitHub Pages. In the repository settings -> Pages, set the source to the default branch and the root folder. The site will be available at `https://<username>.github.io/<repo>`.

Tech
- HTML, CSS, minimal JavaScript. Uses Google Fonts.

Contact
- Email: sric7240@gmail.com
- LinkedIn: https://www.linkedin.com/in/sanka-dimpusri-chaitanya-aaa6ab27a

License
This repository is provided as-is. Add a LICENSE file if you want to apply an open-source license.
