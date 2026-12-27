# Rakshana C — Responsive Portfolio

A two-section responsive portfolio page built from the supplied HTML/CSS starter.

## Run locally
Open `index.html` in a modern browser. No JavaScript or build tools are required.

## Sections
- **About:** introduction, focus areas and profile highlights.
- **Projects:** eight project cards covering web development, computer vision, IoT, robotics and Python.

## Responsive testing
Tested at desktop (1440 × 1000) and mobile (390 × 844). The project grid changes from three columns to two and then one column as the viewport narrows. A narrow 320px viewport was also checked for horizontal overflow.

## What changed
- Replaced the sample About text with a concise introduction based on the supplied resume.
- Added all eight projects supplied in the task brief.
- Reworked the visual design, typography, spacing, navigation and responsive breakpoints.
- Added accessible section labels, visible keyboard focus, reduced-motion support and contact links.

## Testing notes
- Ordinary case: all eight project cards display in the desktop and mobile layouts.
- Boundary case: at a 320px viewport, navigation and cards remain within the viewport without horizontal scrolling.
- Learning: CSS Grid with `minmax(0, 1fr)` and responsive media queries makes it possible to keep cards readable while changing the number of columns.

Contact: rakshanacm@gmail.com
