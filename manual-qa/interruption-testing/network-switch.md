# Network Transition & Reliability (COPILOT)

## Description
Mobile devices are "nomadic". This prompt tests how your app handles the chaotic move between Wi-Fi, 5G, 3G, and "No Connection" states without losing user data.

## Stage: 3 - Functional & Interruption Testing
## Difficulty: Medium
## Tags: #manual #network #interruption #reliability #5G

---

## The COPILOT Prompt

> **C - Context**: You are testing a [APP_TYPE] that requires [REALTIME/OFFLINE-FIRST] data. Users frequently move between corporate Wi-Fi (with firewalls) and public 5G networks.
>
> **O - Objective**: Verify that the app handles network handovers and signal degradation without crashing or duplicating transactions (idempotency).
>
> **P - Persona**: Mobile Network Reliability Engineer.
>
> **I - Input**: 
> - Critical data flows (e.g., checkout, message sync).
> - Target network conditions (Latency, Packet Loss).
>
> **L - Logic Boundaries**: 
> - Focus on the **UI feedback loop**: How does the user know they are offline? (Toasts, Banners, Disabled buttons).
> - Test the **Retry Logic**: Exponential backoff behavior and "Pull-to-Refresh" functionality during signal recovery.
> - Consider **VPN/Proxy** interference and "Captive Portal" (Public Wi-Fi login) scenarios.
>
> **O - Output Format**: Detailed Test Case List with a specific column for "Network Simulation Tool Setting" (e.g., 100ms latency, 10% loss).
>
> **T - Traceability**: Link to the "Mobile App Connectivity Guidelines".

---

## Tips for Success
- Use this with **Charles Proxy** or **Proxyman** for accurate throttling.
- **Thermal Throttling**: Test if the app's sync frequency drops when the device gets hot during heavy network use.
