# MAYA AI — মোবাইল থেকে APK তৈরি

এই প্যাকেজে Android অ্যাপের সোর্স এবং GitHub Actions-এর মাধ্যমে ক্লাউডে APK build করার workflow আছে। এই ZIP নিজে APK নয়।

## APK বানানোর সহজ পথ
1. GitHub-এ সাইন ইন করে New repository তৈরি করুন (Public বা Private)।
2. এই ZIP extract করে ভেতরের সব ফাইল repository-তে upload করুন; `.github/workflows/build-apk.yml`-সহ সব ফাইল রাখতে হবে।
3. GitHub repository-র Actions tab খুলুন। `Build MAYA AI APK` workflow নির্বাচন করে `Run workflow` চাপুন।
4. কাজ শেষ হলে ওই run খুলে Artifacts থেকে `MAYA-AI-APK` ডাউনলোড করুন। ZIP extract করলে `app-debug.apk` পাবেন।

## জরুরি Backend শর্ত
- `backend/` ফোল্ডারে `npm install` ও `npm start` দিয়ে Backend চালানো যায়, কিন্তু Android ফোনে লোকাল Backend চালু রাখলে ফোনের বাইরে থেকে সেটি অ্যাক্সেস করা যায় না।
- ফোনের অ্যাপের `MainActivity.kt`-এ `BACKEND_URL`-এর `https://YOUR-BACKEND-URL/` অংশটি নিজের অনলাইনে deploy করা HTTPS backend URL দিয়ে বদলাতে হবে; তারপর আবার APK build করতে হবে।
- Backend deploy করার সময় `.env.example` কপি করে `.env` বানিয়ে নতুন Groq/ElevenLabs key সার্ভারের secret/env settings-এ দিন। API key কখনো Android source, GitHub repository, বা চ্যাটে লিখবেন না।
- আগের চ্যাটে প্রকাশিত API key-গুলো revoke করে নতুন key তৈরি করুন।

## সীমাবদ্ধতা
এই starter build-এ টেক্সট চ্যাট আছে। Always-on wake word, app launching, reminders, voice input/output এখনো যুক্ত নয়। APK তৈরি হলেও backend URL ও backend service ঠিক না থাকলে AI উত্তর দেবে না।
