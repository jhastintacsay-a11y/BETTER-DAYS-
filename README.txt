BETTER DAYS — GitHub Pages PWA

FILES
- index.html: the website
- manifest.webmanifest: installable app details
- sw.js: offline cache
- icon.svg: app icon

PUBLISH TO GITHUB PAGES
1. Create a GitHub repository, for example: better-days
2. Upload ALL FOUR files to the repository root (not inside another folder).
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose "Deploy from a branch".
5. Choose branch "main" and folder "/ (root)", then Save.
6. Wait for GitHub Pages to publish. Open the URL it gives you.

INSTALL ON ANDROID
1. Open the published GitHub Pages URL in Chrome while online.
2. Wait a few seconds for the page and offline files to cache.
3. Use the "Install app" button if it appears, or Chrome menu → Install app / Add to Home screen.
4. Open Better Days once after installation. Then try airplane mode to test offline access.

IMPORTANT
- The first visit and installation require internet.
- Offline access works after the service worker has installed and cached the app shell.
- This is a static, local-first app. Checklist, journal, mood and goals are stored in that browser/device only; they do not sync between devices.
- Do not clear Chrome site data if you want to keep locally saved entries.
- GitHub Pages must be served over HTTPS for service workers and installation.
