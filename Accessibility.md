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

# 🧱 Accessibility Strategy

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

# ⌨️ Keyboard Accessibility

The application is designed to be fully navigable using a keyboard.

Features include:

- Logical tab order
- Visible focus indicators
- Accessible navigation menus
- Keyboard-friendly forms and buttons
- No keyboard traps

### Planned Testing

- Tab navigation walkthroughs
- Form interaction testing
- Focus visibility checks

---

# 🗣️ Screen Reader Support

Semantic HTML is used throughout the frontend to improve compatibility with screen readers.

Examples include:

```html
<header>
<nav>
<main>
<section>
<button>
<form>
<label>
```

Additional accessibility support includes:

- Descriptive form labels
- Accessible button text
- Proper heading hierarchy (`h1` → `h2` → `h3`)
- ARIA labels where required

Example:

```html
<button aria-label="Remove item from basket">
    Remove
</button>
```

---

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

# Accessibility Testing

Accessibility testing is performed during development using:

| Method | Purpose |
|---|---|
| Manual Keyboard Testing | Ensure keyboard usability |
| Responsive Testing | Verify mobile accessibility |
| Browser Developer Tools | Inspect accessibility structure |
| Lighthouse Audits | Automated accessibility scoring |
| Screen Reader Testing (Planned) | Validate assistive technology support |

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
- Lighthouse Accessibility Audits

---

# Accessibility Notes

Accessibility is considered throughout development rather than added at the end of the project lifecycle.

The goal is to ensure the supermarket platform remains usable, inclusive, and maintainable as the application expands.