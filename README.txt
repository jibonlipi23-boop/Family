পারিবারিক হিসাব — Offline/PWA সংস্করণ

GitHub-এ আপলোড করুন:
- index.html
- manifest.json
- sw.js
- icons/icon-192.png
- icons/icon-512.png

অফলাইন ব্যবহার:
1. প্রথমবার ইন্টারনেট চালু রেখে GitHub Pages-এর অ্যাপটি একবার সম্পূর্ণ খুলুন।
2. কিছুক্ষণ অপেক্ষা করুন যাতে Service Worker ইনস্টল হয়।
3. অ্যাপটি বন্ধ করে আবার খুলে দেখুন।
4. এরপর ইন্টারনেট বন্ধ করলেও অ্যাপের হিসাবের অংশ চালু থাকবে।
5. হিসাব Local Storage-এ থাকে; তাই নেট ছাড়াই নতুন আয়/খরচ যোগ করা যায়।
6. Backup/Restore ব্যবহার করে প্রয়োজন হলে JSON ব্যাকআপ রাখুন।

গুরুত্বপূর্ণ:
- Chrome-এর পুরোনো cache থাকলে একবার Site data clear করে নতুন সংস্করণ খুলুন।
- GitHub Pages-এ icons ফোল্ডারের দুইটি PNG একই পথ ও নাম দিয়ে রাখতে হবে।
- APK বানানোর আগে offline mode, save, report এবং print পরীক্ষা করুন।
