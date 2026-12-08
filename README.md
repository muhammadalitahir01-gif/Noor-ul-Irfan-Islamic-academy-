# Noor-ul-Irfan Islamic Academy — Android starter

This is a Flutter starter project using the academy's supplied logo and banner.

## Included
- Green/gold academy theme and supplied branding assets
- Urdu/English home screen language switch
- Course tiles for Qaida, Quran, duas, kalimas, salah and Islamic studies
- Student admission form UI
- Academy contact email and WhatsApp link
- Monthly fee display: PKR 10,000

## Important: this is a starter, not a production app or APK
The admission form currently validates locally and displays a demo message. It does NOT save student records.
Login, teacher/parent/admin dashboards, live classes, payment collection, receipts, notifications, certificates and cloud storage still need backend integration and testing.

## Build locally
1. Install Flutter SDK and Android Studio.
2. Extract this project.
3. In this folder run:
   `flutter pub get`
4. Connect an Android device or emulator.
5. Run:
   `flutter run`
6. To build an APK:
   `flutter build apk --release`

## Before production
- Create a Firebase project and configure Android app identifiers.
- Add Firebase Authentication, Firestore rules and Cloud Storage only as required.
- Implement role-based access (student, parent, teacher, admin) with server-enforced permissions.
- Integrate a payment provider that supports the academy's registered country and intended international customers. Never store card details in the app.
- Confirm USD tuition amount and exchange/refund policy with the academy.
- Have qualified reviewers verify Quranic Arabic text, translations, tajweed material and audio before publishing.
- Add privacy policy, terms, child-safety/guardian consent, data retention and backup procedures.
- Test payment webhooks and admission flows before accepting real payments.

## Academy details currently configured
- Name: Noor-ul-Irfan Islamic Academy
- Email: noorulirfanislamicacademy@gmail.com
- WhatsApp: +923365124431
- Monthly fee: PKR 10,000
- International USD amount: not yet set
