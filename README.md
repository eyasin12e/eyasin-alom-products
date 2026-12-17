# Eyasin Alom Products — Flutter starter

This is a starter UI for the shopping app and a demo admin screen. It is **not yet a production store or APK**.

## Run it
1. Install Flutter SDK and Android Studio.
2. In terminal, from this folder run:
   `flutter pub get`
   `flutter run`
3. To build Android APK:
   `flutter build apk --release`
   APK output: `build/app/outputs/flutter-apk/app-release.apk`

## Included
- Home collection banner
- Product category chips and sample catalog
- Add to cart / remove from cart / subtotal
- Demo admin dashboard and product list
- Demo Add Product dialog

## Before real launch
Connect Firebase Authentication, Cloud Firestore, Firebase Storage and secure admin role rules.
Implement real product image upload, stock updates, order creation, payment/COD workflow, order tracking, customer support, and admin access protection.
Do not publish or collect customer data until authentication and database security rules are configured.
