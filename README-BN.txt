TRAVELLERS FRIEND V1.0 — DEMO STARTER

এটি একটি মোবাইল-ফ্রেন্ডলি PWA UI prototype।

চালানোর নিয়ম:
1. ZIP ফাইল Extract করো।
2. index.html ফাইল ব্রাউজারে খোলো, অথবা GitHub repository-তে ফাইলগুলো আপলোড করো।
3. GitHub repository Settings > Pages থেকে Deploy from a branch নির্বাচন করে main / root Publish করো।
4. HTTPS লিংক Chrome-এ খুলে browser menu থেকে Install app / Add to Home screen ব্যবহার করো।

এই ডেমোতে:
- Home, Explore, Cart, Orders, Profile navigation
- Demo products, category filter, search
- Cart এবং demo checkout
- Device-local demo order history
- Printable demo invoice
- Demo admin product entry

গুরুত্বপূর্ণ সীমাবদ্ধতা:
- এটি এখনো production store নয়।
- Login, phone OTP, Firebase database, secure admin authorization, real-time order sync এবং payment verification এখনো যুক্ত হয়নি।
- Demo data শুধু একই ব্রাউজার/ডিভাইসের localStorage-এ থাকে; browser data মুছলে হারিয়ে যেতে পারে।
- Admin demo button নিরাপদ নয়। বাস্তব সাইটে এটি প্রকাশ করার আগে সরাতে/সুরক্ষিত করতে হবে।
- bKash/Nagad নম্বর এখানে ইচ্ছাকৃতভাবে যোগ করা হয়নি। দোকানের মালিকের যাচাইকৃত payment details ও refund/order policy যোগ করতে হবে।
- Firebase Admin access অবশ্যই server-side Security Rules দিয়ে সীমাবদ্ধ করতে হবে; শুধু UI-তে button লুকিয়ে রাখলে নিরাপত্তা হয় না।

পরবর্তী ধাপ:
Firebase Authentication (email + phone), Firestore products/orders, Admin UID allowlist security rules, image storage, এবং manual payment reference / transaction ID flow যুক্ত করা।
