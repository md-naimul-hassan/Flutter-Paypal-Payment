# Flutter PayPal Payment

A minimal Flutter demo app showing how to integrate PayPal checkout into a
Flutter application using the [`flutter_paypal_payment`](https://pub.dev/packages/flutter_paypal_payment)
package together with [GetX](https://pub.dev/packages/get) for state
management and navigation.

The app shows a single screen with a "Pay with PayPal" button. Tapping it
opens the PayPal sandbox checkout flow for a sample transaction and reports
success, cancellation, or error back to the app.

## Features

- PayPal checkout flow via `flutter_paypal_payment` (sandbox mode)
- Simple GetX controller (`PaymentController`) that builds the checkout view
  and a sample transaction payload
- Success / error / cancel callbacks wired up with `Get.snackbar` feedback

## Project structure

```
lib/
├── main.dart                       # App entry point (GetMaterialApp)
├── controller/
│   └── payment_controller.dart     # Builds PaypalCheckoutView + transaction data
├── utils/
│   └── screct_kay.dart             # PayPal sandbox clientId / secretKey
└── view/
    └── screen/
        └── payment_screen.dart     # "Pay with paypal" button + navigation
```

## Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart SDK `>=3.4.1 <4.0.0`)
- A PayPal Developer account with a sandbox app to obtain a Client ID and
  Secret ([developer.paypal.com](https://developer.paypal.com/dashboard/applications/sandbox))

## Getting started

1. Clone the repository and install dependencies:

   ```bash
   git clone <repo-url>
   cd Flutter-Paypal-Payment
   flutter pub get
   ```

2. Add your own PayPal sandbox credentials in
   [lib/utils/screct_kay.dart](lib/utils/screct_kay.dart):

   ```dart
   const String clientId = "YOUR_SANDBOX_CLIENT_ID";
   const String secretKey = "YOUR_SANDBOX_SECRET_KEY";
   ```

3. Run the app on your platform of choice:

   ```bash
   flutter run
   ```

## Usage

Tap **Pay with paypal** on the home screen to launch the PayPal sandbox
checkout for a sample order ("Apple", $100). The transaction payload used for
the demo lives in
[lib/controller/payment_controller.dart](lib/controller/payment_controller.dart)
and can be edited to test different amounts, currencies, or item lists.

| Callback    | Behavior                                            |
| ----------- | ---------------------------------------------------- |
| `onSuccess` | Closes the checkout view and shows a success snackbar |
| `onError`   | Closes the checkout view and shows an error snackbar  |
| `onCancel`  | Closes the checkout view and shows a cancel snackbar  |

## Security note

This demo keeps PayPal credentials in a plain Dart file for simplicity. In a
real application, **never ship a PayPal secret key inside client code** —
the secret should stay on a backend server, with the Flutter app only talking
to your own API. Also set `sandboxMode: false` only once you're ready to go
live with production credentials.

## Dependencies

- [`flutter_paypal_payment`](https://pub.dev/packages/flutter_paypal_payment) – PayPal checkout UI/flow
- [`get`](https://pub.dev/packages/get) – state management, routing, snackbars
- [`cupertino_icons`](https://pub.dev/packages/cupertino_icons)

## Resources

- [Flutter documentation](https://docs.flutter.dev/)
- [PayPal Developer Dashboard](https://developer.paypal.com/dashboard/)
