# 🔋 Battery Level App

A simple Flutter application that demonstrates **Platform Channels** by fetching the device’s battery percentage using **native Android (Java)** code.
It shows how Flutter communicates with platform-specific APIs.

---

## Features

* Fetch real-time battery percentage
* Uses **MethodChannel** for Flutter ↔ Java communication
* Error handling for unavailable battery data
* Works on emulator and real Android devices

---

## Screenshots

![Battery 100%](screenshots/100percent.png)

![Battery 58%](screenshots/58percent.png)

---

## Installation

Clone the repository:

```bash
git clone https://github.com/ayanh786/platform_channel_android.git
cd platform_channel_android
```

Install dependencies:

```bash
flutter pub get
```

---

## Usage

Run the app:

```bash
flutter run
```

📌 Make sure to run on:

* Android Emulator
* OR Real Android Device

---

## How It Works

1. Flutter UI sends request using MethodChannel:

   ```dart
   invokeMethod('getBatteryLevel')
   ```
2. Java receives the request
3. Android **BatteryManager API** retrieves battery percentage
4. Result is sent back to Flutter
5. UI updates with battery level

---

## Platform Channel Details

* **Channel Name:**

  ```
  samples.flutter.dev/battery
  ```

* **Method Name:**

  ```
  getBatteryLevel
  ```

---

## Project Structure

```
platform_channel_android/
│
├── lib/
│   └── main.dart
│
├── android/
│   └── app/src/main/java/com/example/batterylevel/MainActivity.java
│
├── screenshots/
│
├── README.md
└── pubspec.yaml
```

---

## Example Output

```
Battery level: 58%
```

---

## Key Concepts

* Platform Channels
* MethodChannel
* Dart ↔ Java communication
* Native API integration

---

## Authors (Group 3)

- 22K-4367 Ayan Hasan
- 22K-4376 Khubaib Ahmed Jamil
- 22K-4482 Muhammad Ahmed
