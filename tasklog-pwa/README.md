# My Backlog PWA

A small installable task backlog. No build step or dependencies.

## Publish free with GitHub Pages
1. Create or sign in to a GitHub account.
2. Create a **public** repository named `my-backlog`.
3. Upload the contents of this folder (keep `index.html` at the repository root, alongside `manifest.webmanifest` and `sw.js`; include the `icons` folder).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main**, folder **/(root)**, then Save.
7. Wait for the deployment to finish. Your site URL will look like `https://YOUR-USERNAME.github.io/my-backlog/`.

GitHub Pages serves sites over HTTPS, which is required for PWA installation and service workers.

## Add to Android home screen
1. Open your published URL in Chrome.
2. Tap the three-dot menu.
3. Choose **Install app** (or **Add to Home screen**, depending on the device/browser).
4. Confirm. Launch it from the new Backlog icon.

## Add to iPhone home screen
1. Open the URL in Safari.
2. Tap **Share**.
3. Choose **Add to Home Screen**.
4. Enable **Open as Web App** if shown, then tap **Add**.

## Data and backups
Tasks are stored in local browser storage on that device and browser profile. They are not synced between devices and may be lost if browser site data is cleared. Use the ↥ export button regularly to download a JSON backup; ↧ imports a backup and replaces the current list.

## Updating
Upload changed files to the same repository. The service worker may keep the previous version briefly; close and reopen the app or refresh after deployment.
