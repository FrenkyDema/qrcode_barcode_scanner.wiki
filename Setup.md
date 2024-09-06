This page outlines the steps to set up the **QRCode & Barcode Scanner** package in your Flutter project.

## 1. Install Flutter and Dart

Before setting up the QRCode & Barcode Scanner package, ensure that you have the Flutter SDK installed. This includes Dart, which comes with Flutter.

- Follow the official guide on installing Flutter: [Flutter Installation Guide](https://flutter.dev/docs/get-started/install).

## 2. Add the Dependency

Add the following dependency in your `pubspec.yaml` file:

```yaml
dependencies:
  flutter:
    sdk: flutter
  qrcode_barcode_scanner: ^1.0.0
```

Run the following command to get the new dependency:

```bash
flutter pub get
```

## 3. Usage in Flutter

The following example demonstrates how to implement the **QRCode & Barcode Scanner** in a Flutter app:

```dart
import 'package:flutter/material.dart';
import 'package:qrcode_barcode_scanner/qrcode_barcode_scanner.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: const Text('QR & Barcode Scanner Example'),
        ),
        body: const ScannerDemo(),
      ),
    );
  }
}

class ScannerDemo extends StatefulWidget {
  const ScannerDemo({super.key});

  @override
  State<ScannerDemo> createState() => _ScannerDemoState();
}

class _ScannerDemoState extends State<ScannerDemo> {
  String? _scannedValue;
  late QrcodeBarcodeScanner _scanner;

  @override
  void initState() {
    super.initState();
    // Initialize the scanner and set the callback for handling scanned values
    _scanner = QrcodeBarcodeScanner(
      onScannedCallback: (String value) {
        setState(() {
          _scannedValue = value;
        });
      },
    );
  }

  @override
  void dispose() {
    // Dispose the scanner when the widget is removed from the tree
    _scanner.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Expanded(
          child: Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                Text(
                  "Scanned value: ${_scannedValue ?? 'none'}",
                  style: const TextStyle(fontSize: 24),
                ),
                const SizedBox(height: 20),
                const Padding(
                  padding: EdgeInsets.symmetric(horizontal: 20.0),
                  child: TextField(
                    decoration:
                        InputDecoration(labelText: 'Focus here to disable scanner'),
                    keyboardType: TextInputType.text,
                  ),
                ),
              ],
            ),
          ),
        ),
        Padding(
          padding: const EdgeInsets.symmetric(vertical: 20.0),
          child: ElevatedButton(
            onPressed: () {
              setState(() {
                _scannedValue = null; // Clear the scanned value
              });
            },
            child: const Text("Clear scanned value"),
          ),
        )
      ],
    );
  }
}
```

This example demonstrates how to scan values using the virtual keyboard and handle them in the app.

---

For additional details on customizing the package, refer to the [Examples](Examples) section.