# Accessibility

Designing an accessible supermarket platform is a core part of ensuring all users can successfully browse products, manage orders, and interact with the system regardless of ability, device, or assistive technology.

This page outlines the accessibility goals, standards, implementation decisions, and future improvements for the project.

---

# Accessibility Goals

The system aims to:

- Provide equal access to all users
- Support keyboard-only navigation
- Ensure compatibility with screen readers
- Maintain readable and scalable text
- Use accessible colour contrast ratios
- Create responsive layouts across devices
- Reduce barriers for users with visual, motor, or cognitive impairments

The project follows accessibility best practices inspired by:

- WCAG 2.1 Guidelines
- Semantic HTML standards
- Responsive web design principles

---

# Accessibility Strategy

| Area | Approach |
|---|---|
| Navigation | Keyboard-accessible navigation and logical tab ordering |
| Colour & Contrast | High contrast UI elements and readable text |
| Forms | Proper labels, validation messages, and focus states |
| Responsive Design | Mobile-first layouts adaptable to screen size |
| Semantic Structure | Use of semantic HTML elements for assistive technologies |
| Images | Alternative text (`alt`) provided where appropriate |
| Error Handling | Clear and understandable feedback messages |
| Interactive Components | Accessible buttons, links, and form controls |

---

## Accessibility Audit - Henry 07/05/2026

An accessibility audit was conducted on the supermarket system using a combination of automated and manual testing methods.

### Testing Methods Used

| Tool / Method | Purpose |
|---|---|
| WAVE Accessibility Tool | Automated accessibility analysis and WCAG issue detection |
| Browser Developer Tools | Inspect semantic HTML structure, accessibility tree, and colour contrast |
| Keyboard Testing | Manual testing of keyboard navigation and focus visibility |

### Key Findings

| Issue | Description | Priority |
|---|---|---|
| Missing page language | Pages used `<html>` without a `lang="en"` attribute | High |
| Missing form labels | Some forms relied on placeholders instead of proper labels | High |
| Missing label associations | Certain `<label>` elements were not linked using `for` and `id` attributes | High |
| Colour contrast failures | Warning/error colours did not meet WCAG AA contrast requirements | Medium |
| Limited keyboard focus styling | No dedicated `:focus-visible` styling for interactive elements | Medium |
| Repeated button names | Buttons such as “Add to Cart” lacked descriptive accessible labels | Medium |
| Missing viewport meta tag | Pages lacked responsive viewport configuration | Medium |

### Planned Improvements

The following fixes were identified as quick accessibility improvements:

1. Add `lang="en"` to all HTML pages
2. Add viewport meta tags for responsive accessibility
3. Properly associate all form labels and inputs
4. Add visible `:focus-visible` styles
5. Improve warning and error colour contrast
6. Add descriptive `aria-label` values to repeated actions

---

Designing an accessible supermarket platform is a core part of ensuring all users can successfully browse products, manage orders, and interact with the system regardless of ability, device, or assistive technology.

This page outlines the accessibility goals, standards, implementation decisions, and future improvements for the project.

---



# Keyboard Accessibility

The application is designed to be fully navigable using a keyboard.

Features include:

- Logical tab order
- Visible focus indicators
- Accessible navigation menus
- Keyboard-friendly forms and buttons
- No keyboard traps

# Colour & Visual Accessibility

The interface aims to maintain strong visual clarity.

Accessibility considerations include:

- Sufficient text/background contrast
- Avoiding colour-only communication
- Readable typography
- Consistent spacing and layout
- Large clickable interaction areas

## Colour Contrast Goals

The project aims to meet WCAG AA contrast recommendations:

| Element | Target |
|---|---|
| Normal Text | 4.5:1 |
| Large Text | 3:1 |
| UI Components | Clearly distinguishable |

---

# Responsive Accessibility

The system is designed to work across:

- Desktop
- Tablet
- Mobile devices

Responsive features include:

- Flexible layouts
- Scalable images
- Mobile-friendly navigation
- Readable text sizing
- Touch-friendly controls

---

# Forms & Validation

Forms are designed to provide clear user feedback.

Accessibility features include:

- Associated labels for all inputs
- Required field indicators
- Clear validation messages
- Error prevention where possible

Example:

```html
<label for="email">Email Address</label>
<input type="email" id="email" name="email" required>
```

---

# Technical Accessibility Decisions

| Decision | Reason |
|---|---|
| Semantic HTML over excessive div usage | Better screen reader compatibility |
| Native HTML controls where possible | Improved built-in accessibility |
| Responsive CSS layouts | Device accessibility |
| Focus styling retained | Keyboard navigation visibility |
| Accessible form structure | Improved usability |

---

# Future Accessibility Improvements

Planned future enhancements include:

- Full WCAG compliance review
- Dark mode accessibility validation
- Expanded screen reader testing
- Accessibility testing automation
- Improved ARIA landmark usage
- Reduced motion preference support
- Accessibility statement page

---

# Accessibility References

Useful resources used during development:

- WCAG 2.1 Guidelines
- MDN Accessibility Documentation
- W3C Web Accessibility Initiative (WAI)
- WAVE Accessibility Tool Documentation

---

# Accessibility Notes

Accessibility is considered throughout development rather than added at the end of the project lifecycle.

The goal is to ensure the supermarket platform remains usable, inclusive, and maintainable as the application expands.