# Reframe Studios website

A single-page static site. No build step, no dependencies to install.

## Run locally
Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

then visit http://localhost:8000

## Publish on GitHub Pages
1. Create a new GitHub repository and push these files to the `main` branch.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` in a minute or two.

## Structure
    index.html     the whole site (HTML, CSS, JS)
    assets/        images used on the page

## Still to replace (placeholders)
- Partner names and job titles (About section)
- One-line descriptions under Tata Motors and MakeMyTrip Foundation
- The note about past work under the Selected Work heading
- LinkedIn link in the footer (currently `#`)
- Contact email (`hello@reframestudios.com`)
- Firm names strip near the top: swap in real logo files if you have the right to use them
- Images are screenshots; replace with the original files for sharper results

## External resources
- Google Fonts (Hanken Grotesk)
- Lenis smooth scroll 1.1.18 via jsDelivr
