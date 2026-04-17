This update introduces the Stage 1B Profile Card, a fully testable, accessible, and responsive UI component built using semantic HTML and modern frontend practices.

The focus of this stage is to ensure that every visible element is machine-testable while maintaining clean UI/UX and accessibility standards.

✨ What’s New
Added a Profile Card component
Implemented strict data-testid coverage for automated testing
Introduced semantic HTML structure
Improved accessibility (a11y) compliance
Added responsive layout support
Integrated dynamic time rendering (milliseconds)

🧩 Features
📦 Core Elements

The profile card includes:

User name
Short biography
Avatar image
Current time (in milliseconds)
Social links
Hobbies list
Dislikes list

Each element is tagged with a required data-testid for test automation.

🧪 Testability

All elements are discoverable using predefined test IDs:

test-profile-card
test-user-name
test-user-bio
test-user-time
test-user-avatar
test-user-social-links
test-user-hobbies
test-user-dislikes

Optional:

test-user-social-<network>
⏱️ Dynamic Time
Displays current epoch time in milliseconds
Based on Date.now()
Can update periodically (500–1000ms) or on render

🧱 Semantic HTML
The component uses meaningful HTML structure:

<article> for the card container
<header> / <h2> for the name
<p> for the bio
<figure> + <img> for avatar
<nav> or <ul> for social links
<section> for hobbies and dislikes

♿ Accessibility
Avatar includes descriptive alt text
All interactive elements are keyboard accessible
Proper focus states implemented
Supports screen readers via:
aria-live="polite" (for time updates, if dynamic)
Maintains WCAG AA color contrast

📱 Responsiveness
Mobile-first layout (stacked)
Tablet and desktop optimized layouts
Flexible design using:
Flexbox or Grid
Handles:
Long text
Multiple list items
Variable content sizes

⚙️ Implementation Notes
Built with:
HTML, CSS and Vanilla JS
Social links:

Open in new tab using:

target="_blank" rel="noopener noreferrer"
Avatar supports:
Image URLs
Uploaded images (converted to URL)

✅ Acceptance Criteria
All required data-testid attributes are present and correct
Time value reflects Date.now() (or close approximation)
Semantic HTML structure is used
Avatar renders correctly with alt attribute
Social links are properly grouped and accessible
Hobbies and dislikes are separate lists
Keyboard navigation works smoothly
Focus states are visible
Layout adapts across mobile, tablet, and desktop
No UI breaking with long or dynamic content

🎯 Goal

This stage reinforces the ability to build components that are:

✅ Testable
✅ Accessible
✅ Responsive
✅ Maintainable