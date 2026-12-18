# My AI Assistant (Android App)

এই প্রজেক্টটি **Kotlin + Jetpack Compose + Material 3** দিয়ে তৈরি। নিরাপত্তার জন্য এতে কোনো private Gemini API key হার্ডকোড করা হয়নি।

## ফোন দিয়েই APK বানানোর নিয়ম (GitHub Actions)

1. আপনার ফোনের ব্রাউজারে [github.com](https://github.com) খুলে লগইন করুন।
2. নতুন একটি Repository তৈরি করুন (নাম: `MyAIAssistant`, Public বা Private)।
3. এই জিপ ফাইলের ভেতরের সব ফাইল (এবং `.github/workflows/build-apk.yml` ফাইলসহ) ওই Repository-তে আপলোড করুন।
4. Repository-এর **Actions** ট্যাবে যান এবং **Build Android Debug APK** সিলেক্ট করে **Run workflow** চাপুন।
5. বিল্ড শেষ হলে (সবুজ টিক চিহ্ন এলে) নিচের **Artifacts** অংশ থেকে `MyAIAssistant-debug-apk` ডাউনলোড করুন।
6. ডাউনলোড করা জিপ আনজিপ করে `app-debug.apk` ফোনে ইনস্টল করুন। (Android "Install unknown apps" অনুমতি চাইতে পারে।)

## রিয়েল Gemini AI যুক্ত করার নিরাপদ উপায়

- কখনোই সরাসরি APK-তে API key দেবেন না।
- GitHub Repository Settings → Secrets and variables → Actions-এ `BACKEND_BASE_URL` সেট করুন অথবা Firebase AI Logic + App Check ব্যবহার করুন।
- ডিফল্ট অবস্থায় অ্যাপটি নিরাপদ ডেমো মোডে চলবে যাতে আপনি ইনস্টল করেই পুরো UI টেস্ট করতে পারেন।
