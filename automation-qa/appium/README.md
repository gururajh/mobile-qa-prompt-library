# 🚀 Appium Automation Prompts

Master mobile automation with high-quality prompts for **Appium**. This section focuses on creating maintainable, scalable, and cross-platform automation suites for Android and iOS.

## 📱 Platform Focus

### Android Testing
Appium's integration with **UiAutomator2** allows for deep interaction with the Android OS. Use these prompts to master Android-specific automation:
- **[Android Driver Capabilities](./android-capabilities.md)**: Standardized W3C capabilities for Android.
- **[Advanced UI Automator Selectors](./android-uiautomator-locators.md)**: Finding elements when resource-ids are missing.
- **[ADB Commands for QA](./android-adb-commands.md)**: Speed up testing with shell commands.
- **[Deep Link Validation](./android-deep-links.md)**: Testing intent-based navigation.

### iOS Testing
(Coming Soon - Leveraging XCUITest driver)

---

## 🛠️ General Appium Prompts
- **[Page Object Model Template](./pom-template.md)**: High-quality structure for your scripts.
- **[Mobile Gestures Prompt](../cross-platform/gestures.md)**: Cross-platform swipe, pinch, and zoom logic.

---

## 💡 Best Practices for Appium
1. **Prefer Accessibility IDs**: The most stable and cross-platform way to locate elements.
2. **Avoid Absolute XPath**: It's slow and brittle. Use class names or UIAutomator selectors instead.
3. **Use Appium Inspector**: Always validate your locators in the inspector before adding them to your scripts.
4. **Clean Session Management**: Ensure your `quit()` commands are always executed to avoid hung sessions on device farms.

---

> [!TIP]
> Use the **[Appium Expert Role](../../cursor-ai/appium-expert.md)** in Cursor AI for real-time coding assistance.
