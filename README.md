echo "# Lepvision-Go-Marinduque" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/winjher/Lepvision-Go-Marinduque.git
git push -u origin main  git remote add origin https://github.com/winjher/Lepvision-Go-Marinduque.git
git branch -M main
git push -u origin main


The fastest route is **Capacitor**. It's a Node.js tool that wraps your existing `index.html` into a real Android/iOS app, so you reuse everything you've built.

**Step 1: Install tools**

- Node.js 20+ and Git
- Android Studio (for Android). iOS needs a Mac with Xcode.

**Step 2: Get your project**

```bash
git clone https://github.com/winjher/Lepvision-Go-Marinduque.git
cd Lepvision-Go-Marinduque
```

**Step 3: Put the web files in a `www` folder**

```bash
mkdir www
mv index.html www/
```

If you have other files (images, CSS), move them into `www` too.

**Step 4: Initialize Node and install Capacitor**

```bash
npm init -y
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
```

**Step 5: Configure the app**

```bash
npx cap init "LepVision Marinduque" com.lepvision.marinduque --web-dir=www
```

**Step 6: Add Android**

```bash
npx cap add android
```

**Step 7: Set your real endpoint**

In `www/index.html`, set `CFG.ENDPOINT` to your Apps Script web app URL. Also replace the placeholder phone and email. Without the endpoint, bookings and seller forms won't be saved.

**Step 8: Sync and open**

```bash
npx cap sync
npx cap open android
```

**Step 9: Run it**

In Android Studio, pick an emulator or a USB-connected phone (with USB debugging on) and press ▶ Run.

**Step 10: Build the release**

In Android Studio: **Build → Generate Signed Bundle / APK**. Create a keystore and keep it safe. Use **AAB** for Google Play, or **APK** to share directly.

**After editing the HTML later**, run:

```bash
npx cap sync
```

then rebuild.

**Things to check:**

- The Google Maps iframe and Apps Script calls need internet, which Capacitor enables by default.
- Set the app icon and splash screen with `npm i -D @capacitor/assets`, then `npx capacitor-assets generate`.
- Google Play needs a privacy policy URL. 
