# Appium Page Object Model (POM) Template

## Description
Generate high-quality, maintainable Page Object Model code for Appium. Supports multiple languages (Java, Python, TS) and best practices like PageFactory or custom locators.

## Difficulty: Hard
## Tags: #automation #appium #pom #java #python

---

## The Prompt

> **Role**: Principal Test Automation Architect
>
> **Task**: Generate a Page Object Class for a specific mobile screen.
>
> **Context**:
> - **Language**: [Java / Python / TypeScript]
> - **Platform**: [Android / iOS / Cross-Platform]
> - **Screen Name**: [e.g., User Profile Screen]
> - **Elements**: [List elements: Save Button, Avatar Image, Bio Field]
>
> **Instructions**:
> 1. Use the **Page Object Model** design pattern.
> 2. Include **MobileBy** or **AppiumFieldDecorator** for locator definitions.
> 3. Add explicit waits (WebDriverWait) for critical element interactions.
> 4. Implement clear, action-oriented methods (e.g., `updateBio(String text)`).
> 5. Include basic Javadoc or Docstrings for each method.
>
> **Output Format**: Clean, production-ready code block.

---

## Tips for Success
- Specify if you want to use **Appium 2.0** features.
- Mention if you are using a wrapper framework like **Selenide** or **Serenity**.
