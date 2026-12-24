# Mahalakshmi G — Portfolio

A responsive personal portfolio built with semantic HTML, CSS, and vanilla JavaScript. No build step or framework is required.

## Project structure

```text
index.html
css/style.css
js/script.js
assets/
  icons/favicon.svg
  images/README.md
  resume/README.md
```

- `index.html` contains the portfolio content, metadata, and accessible controls.
- `css/style.css` contains the color system, responsive layout, and reduced-motion-aware effects.
- `js/script.js` handles the mobile menu, active section, reveal effects, and project filters.
- Add your real profile image to `assets/images/` and resume PDF to `assets/resume/` when ready.

## Run locally

Open `index.html` in a browser. For local preview, you can also run `python3 -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Sign in to GitHub and open [this repository](https://github.com/Maha3407/mahalakshmi-portfolio).
2. Upload or push the website files to the repository's `main` branch. For example:

   ```sh
   git add .
   git commit -m "Update portfolio"
   git push origin main
   ```

3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then select **Save**.
6. Wait for the Pages deployment to finish. The site URL is
   `https://maha432007.github.io/mahalakshmi-portfolio/`.
7. Open the URL and check the page on desktop and mobile. Future pushes to `main` publish updates automatically.

## Personal details to finish

- Replace the resume placeholder with your actual PDF named `Mahalakshmi_G_Resume.pdf`. The download button stays unavailable until that file exists.
- Add project repository links only after you confirm their actual URLs. Cards currently identify their project status and have no invented links.
- Review the skills, internship, education, and certification details before sharing publicly.
- The contact form opens the visitor's default email application; it does not send data to a backend.
