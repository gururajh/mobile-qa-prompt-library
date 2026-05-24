# Advanced Android UI Automator Selectors

## Description
When standard IDs are missing or dynamic, UIAutomator selectors are the most powerful way to find elements on Android. This prompt helps you generate complex selectors based on text, class, or relationship.

## Difficulty: Hard
## Tags: #appium #android #locators #uiautomator

---

## The Prompt

> **Role**: Android Automation Expert
>
> **Task**: Generate a `UiSelector` or `UiScrollable` string for a hard-to-find element.
>
> **Context**:
> - **Target Element**: [e.g., The 'Submit' button inside a specific list item]
> - **Known Attributes**: [e.g., text='Submit', index=2, clickable=true]
> - **Hierarchy Context**: [e.g., It is a child of a RecyclerView]
>
> **Instructions**:
> 1. Provide a selector using `new UiSelector()`.
> 2. If the element is off-screen, provide a `new UiScrollable()` command to scroll until the element is visible.
> 3. Use methods like `textContains()`, `descriptionMatches()`, or `className()` for robustness.
> 4. Explain why this selector was chosen over a simple XPath.
>
> **Output Format**: Code snippet for the specific language (Java/Python) and the raw UIAutomator string.

---

## Tips for Success
- UIAutomator selectors are significantly faster than XPath on Android.
- Use `resourceIdMatches()` if the ID has a dynamic prefix but stable suffix.
