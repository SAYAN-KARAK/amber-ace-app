# Amber Ace for Android

## 1. Get the app on your phone
Push this folder to a new GitHub repository (git init -b main, add, commit, remote add, push).
Open Actions, download the artifact, copy the .apk to your phone, open it and allow installs from that source.

## 2. Create your signing key (once, before any Play upload)
    keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
    base64 -w0 upload.jks > upload.txt        (Ubuntu)

In GitHub: Settings > Secrets and variables > Actions, add
KEYSTORE_BASE64 (contents of upload.txt) and KEYSTORE_PASSWORD.
Back up upload.jks and the password. Never commit them.
Run the workflow again: you get a signed .apk and an .aab.
A test build and a signed build use different keys: uninstall the test build first (progress resets).

## 3. Play Store
1. Create a developer account (one-time US$25) and verify identity.
2. Create the app as a Game. Upload the .aab to a closed test.
3. New personal accounts: 12 testers opted in for 14 days in a row, then apply for production.
4. Store listing: store/icon-512.png, store/feature-1024x500.png, at least 2 landscape screenshots, description.
5. Host privacy-policy.md at a public URL; fill in Data safety and the content rating.

Decide before the first upload: the app ID (io.github.sayan.amberace) can never change.
If you want to charge for the app, set that up before publishing: a free app cannot become paid later.
Do not use "Top Gun" or "F-16" in the store name, description or screenshots text: they are other companies' names.
