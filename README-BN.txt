RANNAGHOR — Android + Website source project

গুরুত্বপূর্ণ:
এই ZIP হলো অ্যাপ/ওয়েবসাইটের source project। এটি এখনই live নয় এবং APK ফাইলও নয়।
একই Supabase backend ব্যবহার করলে Website ও Android app একই account/recipe data ব্যবহার করবে।
Play Store-এ প্রকাশ করা বাধ্যতামূলক নয়।

১) Supabase সেটআপ
- https://supabase.com এ account খুলে New project তৈরি করুন।
- SQL Editor খুলে supabase.sql-এর সম্পূর্ণ কোড কপি করে পেস্ট করুন।
- SQL চালানোর আগে supabase.sql-এ ADMIN_EMAIL-এর দুই জায়গায় আপনার Admin email বসান।
- Authentication > Users থেকে একই email দিয়ে Admin user তৈরি করুন।
- Authentication settings-এ email confirmation চালু থাকলে ব্যবহারকারীদের email verify করতে হবে; OTP sign-in flow ব্যবহার করা হচ্ছে না, তবে signup confirmation email হতে পারে।

২) config.js
- Supabase Project URL এবং anon/public key বসান।
- ADMIN_EMAIL-এ আপনার Admin email লিখুন।
- service_role/secret key কখনও config.js-এ দেবেন না।

৩) Website publish
- এই folder-টি HTTPS hosting-এ publish করতে হবে (যেমন Netlify বা অন্য static hosting)।
- config.js ঠিকমতো বসানোর পর public site-এ approved recipe দেখা যাবে।
- Admin moderation UI এই starter-এ সম্পূর্ণ dashboard হিসেবে নেই; Supabase dashboard থেকে pending recipe status 'approved' বা 'rejected' করতে হবে।

৪) Android APK
- এই project-এ Capacitor config রাখা আছে। APK বানাতে Node.js, Android SDK/Gradle build environment লাগবে।
- Android Studio-সহ কম্পিউটার অথবা নিরাপদ cloud build workflow ব্যবহার করতে হবে। শুধু ZIP extract করলেই APK তৈরি হয় না।
- APK বন্ধুদের দিতে হলে নিজের hosting/বিশ্বস্ত download page-এ রাখুন। Play Store দরকার নেই।

বর্তমান সীমাবদ্ধতা
- Recipe photo input URL হিসেবে; সরাসরি image upload/storage এখনো যুক্ত নয়।
- User profile editing, likes/comments, report/block, full admin dashboard, password reset UI, pagination ও production security review এখনো যোগ করতে হবে।
- Recipe moderation database policy দিয়ে সীমিত; public শুধুমাত্র approved recipe পড়তে পারে।
- Production use-এর আগে developer/security review করানো উচিত।

কোনো password, database password বা secret key কাউকে পাঠাবেন না।
