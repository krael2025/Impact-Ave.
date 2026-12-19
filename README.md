# Impact Ave. website

One-page static site served at impactave.io (deployed by Vercel from the `main` branch).

## Files
- `index.html`: the whole page (HTML, CSS and JavaScript in one file). Fonts load from Google Fonts.
- `logo.png`: the Impact Ave. logo used in the header and footer.

## Contact form
The form sends each enquiry by email through FormSubmit (formsubmit.co), with no server code.
FormSubmit asks the receiving inbox to confirm once: the first enquiry triggers an "Activate form" email, and messages are delivered after that link is clicked.

## Editing
Edit `index.html` directly and push to `main`; Vercel redeploys automatically. The previous design is kept in this repository's git history.
