# ᴰˢ⸙B〄LY

## GitHub থেকে APK বানানোর নিয়ম
1. ZIP Extract করুন।
2. Extract করা ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার (বিশেষ করে `.github`) GitHub repository-এর মূল পেজে Upload files দিয়ে আপলোড করুন।
3. Commit changes করুন।
4. Actions ট্যাবে `Build DS BOLY APK` workflow খুলুন।
5. Run workflow চাপুন অথবা push build শেষ হওয়ার অপেক্ষা করুন।
6. সফল হলে workflow run-এর Artifacts থেকে `DS-BOLY-debug-apk` ডাউনলোড করে ZIP Extract করুন। `app-debug.apk` ইনস্টল করুন।

## সীমাবদ্ধতা
এটি একটি প্রাথমিক নমুনা: LISTEN বোতাম চাপলে একবার কথা শোনে, YouTube/Chrome/WhatsApp খোলে, সময় বলে এবং নম্বরসহ কল কমান্ডে ডায়ালার খোলে। এটি সব ফোন নিয়ন্ত্রণ করে না, নাম বলে কন্টাক্ট খুঁজে কল করে না, সবসময় ব্যাকগ্রাউন্ডে শোনে না, এবং ফোন বন্ধ থাকলে চলে না। এটি debug APK।
