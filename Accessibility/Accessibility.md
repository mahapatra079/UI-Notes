# AXE (web accessibility)

Accessibility is done to enable for the blind people to access the application.

## Tools

- **JAWS** - Screen Reader that helps people to read content on the screen
- **Narrator Tool** - Built-in Windows screen reader for accessibility testing

## Tools For Checking

- AXE Dev Tools => This is a browser extension that helps to identify accessibility issues on the web page.
- AXE CLI => This is a command line tool that helps to identify accessibility issues on the web page.
- AXE API => This is a REST API that helps to identify accessibility issues on the web page.
- AXE Core => This is a JavaScript library that helps to identify accessibility issues on the web page.
- AXE Pro => This is a paid version of AXE that provides additional features and support.

## WCAG 2.0
WCAG 2.0 is a set of guidelines for making web content more accessible to people with disabilities.

## Conclusion

Accessibility is important to ensure that everyone can access and use the web, regardless of their abilities. By using tools like AXE, we can identify and fix accessibility issues to create a more inclusive web experience for all users.

## AXE Product Differences

- **axe-core** - The open-source JavaScript accessibility testing engine used in browser extensions, CLI tools, testing frameworks, and APIs.
- **AXE DevTools** - Browser extension that lets developers run accessibility scans and inspect violations while testing a page.
- **AXE CLI** - Command-line tool used to scan pages and automate accessibility checks in scripts or build pipelines.
- **AXE API** - REST API service used to submit pages or test results for accessibility analysis.
- **AXE Pro** - Paid AXE offering that provides additional testing features, workflows, and support.

## AXE Core Setup

Install axe-core in a JavaScript project:

```bash
npm install --save-dev axe-core
```

Example setup in a browser:

```html
<script src="./node_modules/axe-core/axe.min.js"></script>
```

Example accessibility test in a browser application:

```javascript
axe.run(document, (error, results) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(results.violations);
});
```

In automated tests, install axe-core with the testing library used by the project and assert that the violations array is empty.

## Accessibility Violation Severity

AXE classifies accessibility violations by impact:

- **Critical** - A severe problem that can prevent people with disabilities from using important content or functionality.
- **Serious** - A significant problem that can create major barriers for people with disabilities.
- **Moderate** - A problem that may cause difficulty but does not completely block access in most situations.
- **Minor** - A small usability or accessibility issue that can reduce the overall experience.

Severity should guide prioritization, but every violation should be reviewed and fixed based on the actual impact on users.

## Common Accessibility Checks

AXE commonly checks for issues such as:

- Text and interface color contrast
- Missing or incorrect form labels
- Empty buttons or links
- Missing document language
- Incorrect heading structure
- Missing page landmarks
- Duplicate or invalid IDs
- Keyboard accessibility problems
- Missing alternative text for images
- Incorrect ARIA attributes
- Invalid ARIA relationships
- Focus visibility and focus order
- HTML rules and document structure

## Common Accessibility Fixes

- Use descriptive `alt` text for meaningful images.
- Use `alt=""` for decorative images.
- Associate form controls with visible labels using `<label for="id">` or `aria-label`.
- Provide visible text or an accessible name for every button and link.
- Use heading elements in a logical order, such as H1 followed by H2 and H3.
- Use semantic elements such as `<header>`, `<nav>`, `<main>`, `<aside>`, and `<footer>`.
- Add language metadata with `<html lang="en">`.
- Maintain sufficient color contrast between text and background.
- Do not remove keyboard focus indicators.
- Make sure interactive elements are reachable and operable using the keyboard.
- Use ARIA only when native HTML does not provide the required meaning or behavior.
- Keep ARIA attributes and relationships consistent with the state of the component.

## WCAG Versions and Conformance Levels

- **WCAG 2.0** - The original set of web accessibility guidelines.
- **WCAG 2.1** - Adds guidance for mobile, low vision, and cognitive accessibility.
- **WCAG 2.2** - Adds updated requirements, including improved focus visibility and accessible drag-and-drop alternatives.

WCAG success criteria are grouped into conformance levels:

- **A** - The minimum level of accessibility.
- **AA** - Addresses the common accessibility requirements used by most organizations and legal standards.
- **AAA** - The highest level of accessibility for specialized or enhanced accessibility support.

Most accessibility projects target WCAG 2.1 or WCAG 2.2 Level AA unless another standard or legal requirement specifies a different target.

## Automated and Manual Testing

AXE can automatically detect many common accessibility problems, but automated testing does not check everything. It should be combined with manual testing.

Manual testing should include:

- Navigating the page using only the keyboard
- Checking visible focus and logical focus order
- Opening dialogs and closing them with the keyboard
- Testing menus, tabs, sliders, and custom controls
- Zooming the page to verify readable and usable layout
- Testing with a screen reader such as JAWS or Narrator
- Checking screen reader announcements for headings, links, forms, images, and dynamic updates
- Verifying that error messages are understandable and connected to the correct fields

Automated tools can find potential issues, but they cannot reliably judge every screen reader experience, keyboard workflow, usability problem, or content usability issue.