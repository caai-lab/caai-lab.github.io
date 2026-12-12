# Project memory

## Product intent & audience

- Static, multi-page academic/lab group website (plain HTML/CSS/JS, no build step or package dependencies).
- Pages: Home (index.html), About, Members, Research Areas, Projects, Publications, News, Gallery, Resources, Join Us.
- Audience: prospective students/collaborators, lab members, academic visitors.

## Brand personality & voice

- Professional academic tone; friendly and inviting (suggested "Join Us" page implies recruitment appeal).

## Visual design & UX direction

- Standard multi-page navigation starting from index.html; navigation across all pages via shared site structure.
- Multimedia in use: images and at least one lab video.

## Decisions, constraints & rationale

- Kept as plain HTML/CSS/JS — no npm packages needed; a terminal error during a package-install attempt is harmless and can be ignored.
- Asset filenames contain spaces/unusual characters (e.g., "Professional Photograph.JPG", "lab video.mp4"); flagged as a likely cause if media breaks in preview. Consider renaming with hyphens/underscores if issues arise.

## Open questions & assumptions

- User asked to preview first; awaiting feedback after viewing before making changes.
- Assumed preview starting point (index.html) is the intended homepage.
- No explicit design system or branding details provided yet.