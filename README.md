# Amar.OT — আমার OT খাতা

সম্পূর্ণ অফলাইন-সক্ষম, ইনস্টলযোগ্য PWA।

## GitHub Pages-এ প্রকাশ
1. ZIP খুলে সব ফাইল রিপোজিটরির root-এ আপলোড করুন।
2. পুরোনো `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` প্রতিস্থাপন করুন।
3. GitHub → Settings → Pages → Deploy from branch → `main` → `/(root)` সিলেক্ট করুন।
4. প্রকাশিত সাইট মোবাইল Chrome-এ খুলে মেনু থেকে Add to Home screen চাপুন।

## ডেটা ও হিসাব
- দৈনিক তথ্য একই ফোনের browser local storage-এ থাকে।
- নতুন ডেটা `otkhata-final-v2` key-তে থাকে। আগের `otkhata-final-v2` (days format), `otKhataData_v1` ও `amarOT_private_v1` সংস্করণের ডেটা পড়া/রূপান্তরের চেষ্টা করে।
- নিয়মিত Settings থেকে Backup ডাউনলোড করে রাখুন।
- OT কমপক্ষে ৫ ঘণ্টা হলে ডিফল্ট টিফিন ৳৪০; সেটিংস থেকে হার/সীমা বদলানো যায়।
- মাসিক PDF-এর জন্য Print dialog-এ Save as PDF নির্বাচন করুন; রিপোর্ট landscape A4 এক পৃষ্ঠায় সাজানো। JPG/PNG এক পৃষ্ঠার ছবি হিসেবে ডাউনলোড হয়।

## গুরুত্বপূর্ণ
সরকারি/চাঁদনির্ভর ছুটির তারিখ প্রতি বছরের সরকারি প্রজ্ঞাপন ও চাঁদ দেখার ঘোষণার সঙ্গে মিলিয়ে নিন। কারখানার নিজস্ব ছুটি ক্যালেন্ডারের দিন নির্বাচন করে যোগ করুন।
