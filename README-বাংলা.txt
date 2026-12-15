Android Studio project — হযরত শাহ সূফি আমানত খাঁন রহঃ সুন্নিয়া দাখিল মাদ্রাসা

এই ZIP-এ APK নয়, Android Studio-তে APK বানানোর source project আছে।

APK তৈরির ধাপ:
1. Android Studio ইনস্টল করে ZIP extract করুন।
2. Android Studio > Open > StudentRegistryAndroid ফোল্ডার নির্বাচন করুন।
3. Gradle sync শেষ হতে দিন; Android SDK Platform 35 ইনস্টল করতে হতে পারে।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
5. সফল হলে app/build/outputs/apk/debug/app-debug.apk ফাইল পাওয়া যাবে।
6. ফোনে APK পাঠিয়ে ইনস্টল করতে পারবেন (ফোনে unknown app install অনুমতি দিতে হতে পারে)।

সতর্কতা:
- এই অ্যাপের ডেটা ফোনের নিজস্ব WebView local storage-এ থাকে।
- ফোন ও Windows PC-এর মধ্যে স্বয়ংক্রিয় Sync এখনো নেই।
- শিক্ষার্থীদের আসল তথ্য ব্যবহারের আগে পরীক্ষামূলক তথ্য দিয়ে পরীক্ষা করুন এবং নিয়মিত JSON ব্যাকআপ রাখুন।
- Debug APK পরীক্ষার জন্য; প্রকাশ/বিতরণের জন্য release signing ও নিরাপত্তা পর্যালোচনা দরকার।
