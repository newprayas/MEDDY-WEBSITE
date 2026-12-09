# Meddy website

The public landing pages for Prayas's two medical-student apps: **Meddy** and **MedSnap**. It is a plain website (HTML, CSS and JavaScript, no framework), so you can open the files straight in a browser.

## Pages (in `Meddy_web/`)
- `index.html` is **Meddy: Ask. Learn. Verify.** Meddy organises your medical books and answers questions only from them, with the exact book and page as a citation (for example "page 376 of Bailey and Love"). It has a drug-questions feature and a three-step "how to start" guide (open the app in your phone's browser, create a subject chat, add books from the library).
- `medsnap.html` is **MedSnap: Capture & Organize**, the landing page for the photo-notes app (see `Phone and Flutter apps/MedSnap`).
- `medsnap-install.html` is "How to get MedSnap", the install steps. The APK itself belongs in `Medsnap apk/`.
- `styles.css` and `script.js` are shared by all pages. Screenshots are in `assets/` and the other asset folders.

## Run it
Open `Meddy_web/index.html` in a browser. To preview the way a host would serve it:
```
cd Meddy_web
python3 -m http.server 8000
```
and go to http://localhost:8000.

## Other files
- `web_asset/` and `better icons.png` hold the source images and icons.
- The `Medsnap apk` folder is empty here, so add the APK before publishing the install page.
