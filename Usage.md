This section will guide you through how to integrate and use the `QrcodeBarcodeScanner` library in your Flutter application. The library enables you to capture keyboard input from devices like barcode scanners and interpret it as barcode or QR code data.

### Step 1: Install the Package

Add the following line to your `pubspec.yaml` file under `dependencies`:

```yaml
dependencies:
  qrcode_barcode_scanner: ^<latest_version>
```

Replace `<latest_version>` with the latest version of the package available on [pub.dev](https://pub.dev/packages/qrcode_barcode_scanner).

Then, run the following command in your terminal to fetch the dependencies:

```bash
flutter pub get
```

### Step 2: Import the Library

To use the `QrcodeBarcodeScanner` in your project, import the library into your Dart file:

```dart
import 'package:qrcode_barcode_scanner/qrcode_barcode_scanner.dart';
```

### Step 3: Basic Setup

Initialize the `QrcodeBarcodeScanner` in your `initState()` method, and provide a callback function to handle scanned codes. Here's a simple example:

```dart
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
          _scannedValue = value; // Update scanned value in UI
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
    return Scaffold(
      appBar: AppBar(
        title: const Text('QR & Barcode Scanner Example'),
      ),
      body: Column(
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
                  // Add a text field to demonstrate focusing (which disables the scanner)
                  const Padding(
                    padding: EdgeInsets.symmetric(horizontal: 20.0),
                    child: TextField(
                      decoration: InputDecoration(labelText: 'Focus here to disable scanner'),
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
      ),
    );
  }
}
```

### Step 4: Handling Scanned Data

The `QrcodeBarcodeScanner` class listens for keyboard input, simulating a QR code or barcode scan. It sends the full scanned code to the provided `onScannedCallback`.

- **Callback Example**: In the above example, we define the `onScannedCallback` to update the `_scannedValue` variable with the scanned barcode or QR code.
- **Displaying Scanned Data**: The `Text` widget in the `build` method displays the scanned value in real-time.

```dart
QrcodeBarcodeScanner(
  onScannedCallback: (String value) {
    setState(() {
      _scannedValue = value; // Handle the scanned value here
    });
  },
);
```

### Step 5: Avoid Scanner Conflicts

When a text input field (such as `TextField`) is focused, the scanner automatically stops listening to keyboard events, allowing the user to type into the input field without interference. This is useful when you have input fields that are part of your UI and don’t want to capture barcodes while typing.

- **Usage of TextField**: The example includes a `TextField` widget that disables the scanner when focused.

```dart
const Padding(
  padding: EdgeInsets.symmetric(horizontal: 20.0),
  child: TextField(
    decoration: InputDecoration(labelText: 'Focus here to disable scanner'),
    keyboardType: TextInputType.text,
  ),
);
```

### Step 6: Cancel a Scan

You can cancel an ongoing scan using the `cancelScan()` method. This is useful when you want to manually interrupt a scanning process.

```dart
_scanner.cancelScan();
```

### Step 7: Dispose Resources

Remember to properly dispose of the `QrcodeBarcodeScanner` instance when it's no longer needed to free up resources.

```dart
@override
void dispose() {
  _scanner.dispose();
  super.dispose();
}
```

### Example Usage

The below image illustrates the behavior of the `QrcodeBarcodeScanner`. When a barcode or QR code is scanned via the keyboard input, the code is displayed in real-time, and the user can clear the scanned value with a button.