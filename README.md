# KSEBL Monitoring - 3-Phase Fault Detection System
## Flutter Mobile Application

A real-time electrical fault detection and monitoring system for 3-phase power distribution networks.

---

## 📱 Project Overview

This Flutter mobile application provides comprehensive monitoring and fault detection capabilities for KSEBL's electrical power distribution infrastructure. It connects to ESP32 hardware via WebSocket to receive real-time voltage, current, and fault data from a 3-phase electrical system.

### Key Features

✅ **Real-time Monitoring**
- Live voltage and current measurements for all three phases (R, Y, B)
- Circular gauge visualizations with animated needles
- Historical data charts (last 12 data points)
- WebSocket-based communication with ESP32

✅ **Fault Detection & Location**
- Automatic phase cut detection
- Load drop detection with RC timing method
- Precise fault location identification (pole number and distance)
- Real-time fault log with FIFO queue (last 10 faults)
- Fault resolution tracking system

✅ **Power Analysis**
- Real-time power consumption monitoring
- Total energy calculation (Wh)
- Estimated cost calculation (₹7.50/kWh)
- Load factor percentage
- Per-phase power breakdown

✅ **Authentication & Security**
- Firebase Authentication integration (email/password)
- Role-based access control (Engineer/Worker)
- Secure user profile management

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.8.1 or later)
- Android Studio / VS Code
- Android device or emulator
- ESP32 hardware (optional, for testing with real data)

### Installation

1. **Install dependencies**
   ```bash
   flutter pub get
   ```

2. **Configure ESP32 IP**
   - Default IP: 10.189.10.133
   - Update in app settings after launching

3. **Run the app**
   ```bash
   flutter run
   ```

4. **Build APK**
   ```bash
   flutter build apk --release
   ```

---

## 📡 ESP32 Integration

### WebSocket Connection
- **URL**: `ws://<ESP32_IP>:81`
- **Port**: 81
- **Protocol**: JSON over WebSocket
- **Update Rate**: Every 250ms

### Message Format Example
```json
{
  "voltage_R": 12.5,
  "current_R": 0.85,
  "power_R": 10.625,
  "status_R": "NORMAL",
  "relay_R": false,
  "pole_R": 2,
  "distance_R": 0.5333
}
```

---

## 📊 Current Status

### ✅ Completed Features
- ✓ Flutter project setup with all dependencies
- ✓ Data models and interfaces
- ✓ WebSocket service with auto-reconnection
- ✓ Authentication screens (Firebase ready)
- ✓ Monitoring dashboard with gauges and charts
- ✓ Fault detection and logging system
- ✓ Power analysis section
- ✓ Android build configuration

### 🚧 Pending Features
- Phase Graphs Page (detailed historical graphs)
- History & Download Page (Excel/CSV export)
- Real-Time 3D View (pole visualization)
- Push notifications (FCM)
- Offline mode with Hive database

---

## 🔧 Technical Stack

- **Framework**: Flutter/Dart
- **State Management**: Provider
- **Charts**: FL Chart
- **Real-time**: WebSocket
- **Backend**: Firebase Auth & Firestore

---

## 🎨 App Screenshots

The app features:
- Dark theme with custom color scheme
- Animated circular gauges for voltage/current
- Real-time charts and graphs
- Phase-specific color coding (Red/Yellow/Blue)
- Live connection status indicator
- Fault log panel with resolution tracking

---

## 📞 Support

For detailed implementation guide, refer to `FLUTTER_APP_DEVELOPMENT_GUIDE.md`

---

**Built with ❤️ using Flutter**
