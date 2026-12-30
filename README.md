# আমার অ্যাপ (Android + iOS)

## Android APK (computer-এ কিছু install ছাড়া)
1. github.com-এ নতুন repository বানিয়ে এই folder-এর সব file upload করুন (`.github` folder সহ)।
2. Actions tab > Android APK > শেষ হলে `my-app-apk` download করুন।
3. zip খুলে APK phone-এ install করুন।

## iOS (Mac + Xcode লাগবে)
    npm install
    npx cap add ios
    node scripts/permissions.js
    npx cap sync ios
    npx cap open ios
Xcode-এ Signing-এ নিজের Apple ID দিয়ে iPhone-এ Run করুন।
App Store-এ দিতে Apple Developer account লাগবে।
