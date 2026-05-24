# Mobile Automation Log Analyzer

## Description
Diagnose failing Appium or Native tests by analyzing Logcat (Android) or Console Logs (iOS) and cross-referencing them with the test code.

## Stage: 4 - Test Execution & Debugging
## Difficulty: Hard
## Tags: #automation #debugging #logs #appium #android #ios

---

## The COPILOT Prompt

> **C - Context**: A mobile automation test [TEST_NAME] failed on [DEVICE_OS].
>
> **O - Objective**: Determine the root cause of the failure (e.g., Flaky locator, App crash, Network timeout, or Environment issue).
>
> **P - Persona**: Senior SDET specializing in mobile infrastructure and troubleshooting.
>
> **I - Input**: 
> - **Test Code**: [TEST_CODE_SNIPPET]
> - **Error Message**: [FAILURE_MESSAGE]
> - **Device Logs**: [LOGCAT_OR_CONSOLE_LOGS]
>
> **L - Logic Boundaries**: Analyze the sequence of events leading up to the failure. Distinguish between "Application Errors" (Bugs) and "Automation Errors" (Flaky scripts).
>
> **O - Output Format**: 
> 1. **Root Cause Analysis (RCA)**: 1-2 sentences explaining the "Why".
> 2. **Hypothesis**: Why it failed this time vs. passing before (if relevant).
> 3. **Fix Suggestions**: Code changes or configuration updates.
> 4. **ADB/Shell Commands**: Commands to verify the fix manually.
>
> **T - Traceability**: Reference specific timestamps or line numbers from the logs.

---

## Tips for Success
- Provide at least 30 seconds of logs *before* the failure for better context.
- Specify if you are using a Cloud Device Farm, as their logs often have specific "Session IDs".
