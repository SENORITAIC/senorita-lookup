SENORITA PRODUCT LOOKUP - HOME-SCREEN APP
==========================================

This folder is a small app that wraps your Apps Script web app so salespeople can
install it on the phone's home screen. It opens full screen with the SENORITA icon,
without the Chrome address bar.

1. PASTE YOUR LINK (once)
   Open index.html in Notepad. Find this line:
       var APP_URL = 'PASTE-YOUR-WEB-APP-URL-HERE';
   Replace PASTE-YOUR-WEB-APP-URL-HERE with your web app link
   (Apps Script > Deploy > Manage deployments > Web app URL, it ends with /exec).
   Keep the quotes. Save.

2. PUT IT ONLINE (free, with GitHub Pages)
   a. Go to github.com and sign in (or create a free account).
   b. Click + (top right) > New repository. Name: senorita-lookup. Choose Public. Click Create repository.
   c. Click "uploading an existing file". Drag in everything from this folder:
      index.html, manifest.webmanifest, sw.js and the icons folder. Click Commit changes.
   d. Open Settings > Pages. Under "Build and deployment" choose Source: Deploy from a branch,
      Branch: main, folder: / (root). Click Save.
   e. After 1 to 2 minutes the app is live at:
          https://YOUR-GITHUB-NAME.github.io/senorita-lookup/

3. SHARE WITH SALESPEOPLE
   Send that link on WhatsApp.
   Android: open the link in Chrome, tap "Install" on the bar at the top
            (or tap the three dots > Install app / Add to Home screen).
   iPhone:  open the link in Safari, tap Share > Add to Home Screen.
   After that they open SENORITA Lookup from the home screen.

GOOD TO KNOW
- New versions of the Apps Script appear in the app by themselves. Keep updating with
  Deploy > Manage deployments > pencil > New version, so the /exec link never changes.
- Inside the app each salesperson signs in once more, and the picture model downloads
  once more (the installed app keeps its own storage, separate from Chrome).
- The GitHub repository is public, so anyone who looks can see the web app link in
  index.html. If that matters, set a STAFF_PIN in Code.gs.
- The admin page stays on your computer: your /exec link with ?page=admin at the end.
- To change the link later: on GitHub open index.html > pencil (edit) > change the
  APP_URL line > Commit changes. Phones pick it up the next time they open the app.
