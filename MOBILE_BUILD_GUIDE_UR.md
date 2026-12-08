# موبائل سے APK بنانے کا طریقہ

1. GitHub اکاؤنٹ بنائیں: https://github.com/signup
2. GitHub میں New repository بنائیں، مثلاً `noor-ul-irfan-academy`۔
3. اس ZIP کو Extract کرنے کی ضرورت نہیں؛ GitHub repository میں اس کے اندر موجود تمام فائلیں اور `.github` فولڈر اپ لوڈ کریں۔ اگر موبائل پر hidden `.github` فولڈر اپ لوڈ نہ ہو تو GitHub ویب سائٹ پر Add file > Create new file سے `.github/workflows/build-apk.yml` بنائیں اور ZIP والے فولڈر سے اس کا مواد پیسٹ کریں۔
4. Repository میں Actions ٹیب کھولیں۔
5. `Build Noor-ul-Irfan Android APK` workflow منتخب کریں۔
6. `Run workflow` دبائیں اور build مکمل ہونے کا انتظار کریں۔
7. کامیابی کے بعد workflow run کے نیچے Artifacts میں `noor-ul-irfan-android-apk` ZIP ڈاؤن لوڈ کریں۔
8. Artifact ZIP کو فون میں extract کریں؛ اس میں `app-debug.apk` ہوگی۔ اسے پہلے اپنے فون پر ٹیسٹ کریں۔

اہم:
- یہ debug APK ہے، ابتدائی ٹیسٹنگ اور محدود شیئرنگ کے لیے۔ اسے عوامی/پروڈکشن ریلیز نہ سمجھیں۔
- یہ موجودہ ابتدائی ڈیمو ایپ بنائے گی؛ داخلہ فارم ابھی سرور میں محفوظ نہیں کرتا۔ Firebase، اصل لاگ اِن، فیس گیٹ وے، کلاسز اور دیگر فیچرز بعد میں بنانا ہوں گے۔
- Google Play Store کے لیے الگ signed release build، privacy policy، testing اور Play Console مراحل درکار ہوں گے۔
- کسی بھی غیر معتبر شخص کو GitHub پاس ورڈ، OTP یا ادائیگی کی معلومات نہ دیں۔
