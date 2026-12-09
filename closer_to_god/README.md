# Closer to God — free public app starter

This is a responsive Progressive Web App (PWA). It can be published as a free public website and installed on supported phones and computers.

## Publish it free with GitHub Pages

You need a free GitHub account. GitHub Pages supports public repositories on the free plan.

1. Sign in to GitHub and create a **new public repository** named `closer-to-god`.
2. Download and extract `closer_to_god_app.zip` on your computer.
3. Open the extracted `closer_to_god` folder. Upload the files inside it (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and `README.md`) to the root of your new repository. Do not upload the ZIP as the only file.
4. On GitHub, open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch **main** and folder **/(root)**, then Save.
7. Wait for GitHub Pages to publish. Your public address will be:
   `https://YOUR-GITHUB-USERNAME.github.io/closer-to-god/`
   Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

The published site uses HTTPS, which is required for installable PWA features and service workers.

## Install it on a phone

- **iPhone/iPad:** Open the published website in Safari → Share → Add to Home Screen.
- **Android:** Open the published website in Chrome → menu (⋮) → Install app or Add to Home screen.
- **Computer:** In a supported browser, use the install icon in the address bar or the browser menu's Install option.

Browser menus differ slightly by device and version.

## Offline use

Open the published app while online at least once so its app shell can be cached. After that, the app shell and core screens should open offline on supported browsers. Some external images may not load offline.

## Privacy and data limits

- This version stores prayers, journal entries, reflections, checklists, and reading-plan progress in browser storage on the current device.
- Those entries do **not** sync to other devices. Clearing browser data can erase them.
- Do not use this prototype to store sensitive or highly private information.
- There is no account system, cloud database, AI assistant, push notification service, or community feed yet.
- A public app does not mean users' private entries are public; local entries stay in that browser. Do not add public sharing without careful privacy controls and moderation.

## Costs

The app itself has no user subscription or paid feature requirement. GitHub Pages can host a public static site on its free plan, subject to GitHub's current usage policies and limits. A custom domain, cloud sync/database, email delivery, AI API usage, and app-store developer accounts may have separate costs. This project does not require those to run as a public PWA.

## Updating the app

Edit the files in your repository and commit the changes to the `main` branch. GitHub Pages will publish the update.

## Current features

- Responsive home dashboard
- Daily verse rotation
- Daily faith checklist and progress
- Prayer writing and saved prayer list
- Gratitude journal and Bible reflections
- Two Bible reading plans
- PWA manifest and service worker for install/offline app shell

This is a working starter app, not a fully managed commercial service. Before broad promotion, test accessibility, privacy, security, and offline behavior on the devices you want to support.
