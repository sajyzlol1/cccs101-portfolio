
# Bug Log

**Project:** CCCS 101 Web-Based E-Portfolio  
**Date:** December 10, 2026

| No. | Issue Found | Fix Applied | Status |
|---|---|---|---|
| 1 | Contact form fields were not properly aligned. | Used flexbox to arrange the fields vertically. | Fixed |
| 2 | Send Message button was too close to the message box. | Added spacing using CSS margin. | Fixed |
| 3 | Skip link did not visibly move keyboard focus to the main content. | Added tabindex="-1" to the main element. | Fixed |
| 4 | Footer did not stay at the bottom on pages with little content. | Used a flexbox layout on the body and flex: 1 on main. | Fixed |
| 5 | Horizontal scrolling occurred on the Projects page at 320px screen width. | Added responsive CSS rules to prevent horizontal overflow and keep content within the screen. | Fixed |

## Retesting

The affected layouts and skip navigation were checked again after applying the fixes.

The mobile layout was also retested at 320px and 375px. Both screen widths displayed correctly without horizontal scrolling.
