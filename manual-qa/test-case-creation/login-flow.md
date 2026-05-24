# Mobile Login Flow Validation (COPILOT)

## Description
Generate a high-coverage test suite for mobile authentication. This prompt focuses on modern mobile auth patterns like Biometrics, Credential Manager, and Cross-Device synchronization.

## Stage: 2 - Test Design
## Difficulty: Easy
## Tags: #manual #login #ui #biometrics #security

---

## The COPILOT Prompt

> **C - Context**: You are testing the Authentication module of a [MOBILE_APP_TYPE] on [OS_VERSION]. The app uses [AUTH_METHODS] and must comply with [SECURITY_STANDARDS, e.g., HIPAA, GDPR].
>
> **O - Objective**: Generate a comprehensive test matrix covering the end-to-end login lifecycle, emphasizing mobile-specific interruptions and accessibility.
>
> **P - Persona**: Senior Mobile Security & UX Specialist.
>
> **I - Input**: 
> - UI Wireframes or description.
> - Supported Auth Providers (Google, Apple, Microsoft).
> - Biometric requirements (FaceID, Fingerprint).
>
> **L - Logic Boundaries**: 
> - Focus on mobile-specific behaviors: Keyboard types (Email vs Numeric), Auto-fill from SMS/Paste, and token persistence after app updates.
> - Consider "State Persistence": What happens if the app is killed by the OS in the middle of an OAuth flow?
> - Exclude backend server-side validation logic unless it impacts the mobile client's error handling.
>
> **O - Output Format**: Markdown Table with columns: Category, Scenario, User Action, Expected Result (Mobile UI & Haptics), and Risk Level.
>
> **T - Traceability**: Map scenarios to the "Universal Mobile Authentication" checklist.

---

## Tips for Success
- **Deep Linking**: Test if clicking a password-reset link opens the app directly or stays in the browser.
- **Biometric Failover**: What happens if FaceID fails 3 times? Does it gracefully revert to PIN/Password?
- **Android 14+**: Mention if you need to test the new "Credential Manager" API.
