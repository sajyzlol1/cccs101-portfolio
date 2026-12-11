
# Quality Assurance Log

**Project:** CCCS 101 Web-Based E-Portfolio  
**Testing Date:** December 10-11, 2026
**Browser:** Google Chrome and Microsoft Edge

## 1. HTML Validation

| Page | Result |
|---|---|
| index.html | Passed |
| about.html | Passed |
| projects.html | Passed |
| domains.html | Passed |
| reflections.html | Passed |
| contact.html | Passed |

All six HTML pages passed W3C validation with no errors or warnings.

## 2. CSS Validation

| File | Result |
|---|---|
| css/style.css | Validated |

## 3. Responsive Design Testing

| Screen Width | Device Type | Evidence |
|---|---|---|
| 1280px | Desktop | responsive-desktop-1280.png |
| 768px | Tablet | responsive-tablet-768.png |
| 375px | Mobile | responsive-mobile-375.png |

## 4. Accessibility Testing

| Test | Result |
|---|---|
| Lighthouse Accessibility | 100/100 |

## 5. Evidence

Screenshots of the HTML validation, CSS validation, responsive testing, and Lighthouse accessibility report are stored in the `evidence` folder.

## 6. Updated CSS Validation and Responsive Retesting

**Testing Date:** December 11, 2026

### CSS Validation

| File | Result |
|---|---|
| css/style.css | Passed – No errors found |

### Responsive Retesting

| Screen Width | Result |
|---|---|
| 320px | Passed – No horizontal scrolling observed. |
| 375px | Passed – No horizontal scrolling observed. |

### Retesting Notes

The CSS was updated to prevent horizontal overflow on smaller screens. The updated stylesheet was checked using the W3C CSS Validator and passed without errors.

### Evidence

- css-validation-updated.PNG – Updated CSS validation result (December 11, 2026).

### Keyboard Accessibility Testing

| Test | Result |
|---|---|
| Skip to main content | Passed |
| Visible keyboard focus | Passed |
| Navigation using Tab | Passed |
| Opening links using Enter | Passed |

**Result:** All six navigation links were successfully accessed and tested using keyboard-only navigation.

### Cross-Browser Testing

| Browser | Pages Tested | Result |
|---|---|---|
| Google Chrome | All six pages | Passed |
| Microsoft Edge | All six pages | Passed |

**Result:** All six portfolio pages displayed correctly in Microsoft Edge.
