# Mobile Testing Best Practices

Quality Assurance for mobile applications requires a different mindset than web testing. Here are the core best practices to follow.

## 1. Test on Real Devices
While emulators and simulators are great for development, they don't replicate:
- Real-world battery consumption.
- Hardware throttling (thermal).
- GPS and sensor accuracy.
- Network latencies on cellular data.

## 2. Emphasize Interruption Testing
Mobile devices are "interruption machines". Your app must handle:
- Incoming calls/SMS.
- Low battery alerts.
- Push notifications from other apps.
- OS-level updates.

## 3. Prioritize Performance
Users will uninstall apps that are slow or drain battery. Always monitor:
- **Frame Rate (FPS)**: Aim for a steady 60fps.
- **Memory Footprint**: Watch out for leaks during screen transitions.
- **Battery Impact**: Use tools like Xcode Instruments or Android Profiler.

## 4. Master the Mobile UI
- **Touch Targets**: Ensure buttons are at least 44x44 points (iOS) or 48x48 dp (Android).
- **Gestures**: Test for swiping, pinching, and long-presses.
- **Accessibility**: Support Screen Readers (TalkBack/VoiceOver) from Day 1.

## 5. Automation Strategy
- **Accessibility IDs**: Always use Accessibility IDs for locators. They are the most stable way to find elements across iOS and Android.
- **Avoid Thread.sleep()**: Use explicit waits to handle the asynchronous nature of mobile networks.
- **Clean State**: Ensure each test starts with a clean app state (clear cache/data).

---

> [!NOTE]
> These practices are integrated into the prompts provided in this library.
