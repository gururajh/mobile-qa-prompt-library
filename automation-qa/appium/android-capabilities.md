# Android Driver Capabilities Generator (COPILOT)

## Description
Generate bulletproof W3C-standard Appium Options. This prompt ensures your Android session starts every time, handling permissions, unlocking, and cloud-farm specifics.

## Stage: 3 - Automation Development
## Difficulty: Easy
## Tags: #appium #android #capabilities #setup #w3c

---

## The COPILOT Prompt

> **C - Context**: You are setting up an Appium [VERSION] session for an Android [OS_VERSION] app on a [DEVICE_ENVIRONMENT].
>
> **O - Objective**: Generate the `UiAutomator2Options` (Java) or dictionary (Python) required to launch the app in a "Clean" or "Persistent" state.
>
> **P - Persona**: Appium Infrastructure Architect.
>
> **I - Input**: 
> - App Source (APK path or Package/Activity).
> - Automation requirements (No Reset, System Permissions, Screen Recording).
> - Cloud Provider details (if any).
>
> **L - Logic Boundaries**: 
> - Use only **W3C Standard** capabilities (prefixed with `appium:`).
> - Optimize for session speed: Use `skipServerInstallation` or `skipDeviceInitialization` if relevant.
> - Include troubleshooting capabilities like `printPageSourceOnFindFailure`.
>
> **O - Output Format**: Production-ready code block in the requested language.
>
> **T - Traceability**: Reference the official Appium UiAutomator2 Driver documentation.

---

## Tips for Success
- **Biometric Bypass**: Ask the AI to include `allowTestPackages` if you need to use system-level bypasses.
- **Headless Mode**: Specify if you are running on a CI/CD Linux runner (Docker) without a physical display.
