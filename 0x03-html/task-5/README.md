# Task 5: Accessibility and Debugging

## 1. Accessibility Improvements
All four website pages include:
- Skip links to main content.
- Semantic HTML structure.
- Clearly labelled navigation.
- Meaningful links and form labels.

## 2. Keyboard Accessibility
- Tab: Move forward.
- Shift + Tab: Move backward.
- Enter: Activate links.
- Space: Activate buttons and checkboxes.
- Arrow keys: Navigate radio groups and select controls.

## 3. Broken HTML Issues
The broken.html page demonstrates:
1. Missing language attribute.
2. Missing character encoding.
3. Missing viewport metadata.
4. Missing page description.
5. Image without alternative text.
6. Incorrect heading order.
7. Unclear link text.
8. Clickable div instead of a button.
9. Input without a label.
10. Checkbox without a label.
11. Incorrect aria-expanded usage.
12. Second image without alternative text.
13. Obsolete font element.
14. Table without proper headings.
15. Iframe without a descriptive title.

## 4. Fixed HTML
The fixed.html page corrects these issues using semantic HTML, labels, descriptive links, proper headings, table headings, and alternative text.

## 5. No ARIA Is Better Than Bad ARIA
Incorrect ARIA can confuse assistive technologies. Native HTML elements should be preferred whenever possible.

## 6. aria-expanded
aria-expanded communicates whether content is expanded or collapsed. Use it only when a control actually expands or collapses content.

## 7. Testing
The W3C Nu Checker reported no errors or warnings for the four main website pages and fixed.html.

Lighthouse accessibility scores still need to be checked.
