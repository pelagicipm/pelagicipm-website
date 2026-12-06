# Pelagic Integrated Pest Management

Public marketing site for Pelagic Integrated Pest Management LLC (pelagicipm.com). Plain static HTML and CSS. Hostinger serves the repository as files. There is no build step and no server code.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `services.html` | Services |
| `capabilities.html` | Federal capability statement |
| `about.html` | Why Pelagic |
| `contact.html` | Contact |
| `404.html` | Missing-page message |

Shared styling is `css/styles.css`. `js/nav.js` only opens and closes the mobile menu. Without JavaScript the menu links stay visible.

`pelagic_mark_240.png` at the repository root is the email-signature image. After deploy it must remain available at `https://pelagicipm.com/pelagic_mark_240.png`. Do not rename or move it.

`assets/pelagic_logo_full.png` is the full logo. Favicon files are `favicon.ico` and `assets/favicon-32.png`.

IBM Plex Sans (one typeface, regular and semibold) is self-hosted in `fonts/` under the SIL Open Font License. See `fonts/OFL.txt`.

## Hostinger Git deploy

The site is deployed with Hostinger’s Git deployment into `public_html`.

1. In hPanel, open **Websites → Advanced → Git**.
2. Set the repository URL.
3. Set the branch to `main`.
4. Set the install path to `public_html`.
5. Enable the auto-deploy webhook.

A push to `main` updates `public_html`. `index.html` at the repository root is the homepage. Links are relative, so the same files work at the domain root.

`.htaccess` sets `index.html` as the directory index, turns off directory listings, and sends unknown URLs to `404.html`.

## Before the business license is issued

The Texas Department of Agriculture structural pest control business license is not issued yet. Until it is:

- Every HTML page includes `<meta name="robots" content="noindex">`.
- `robots.txt` disallows all crawlers (`Disallow: /`).
- The footer has an HTML comment where the license number will go. Texas requires the license number on advertising once the business is licensed.
- On `capabilities.html`, the “Download capability statement (PDF)” button is commented out. The file `assets/pelagic-capability-statement.pdf` is not in the repository yet. Leave the button commented out so the site does not show a broken link.

## When the license is issued

1. Remove `<meta name="robots" content="noindex">` from every HTML page: `index.html`, `services.html`, `capabilities.html`, `about.html`, `contact.html`, and `404.html`.
2. Edit `robots.txt` and replace `Disallow: /` with `Allow: /`.
3. On every page, replace the footer HTML comment with the TDA structural pest control business license number.
4. Add `assets/pelagic-capability-statement.pdf`, then uncomment the download button on `capabilities.html`. Do not uncomment that button until the PDF file is in the repository.
