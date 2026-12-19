# Impact Ave. website

One-page static site served at impactave.io (deployed by Vercel from the `main` branch).

## Files
- `index.html`: the whole page (HTML, CSS and JavaScript in one file). Fonts load from Google Fonts.
- `logo.png`: the Impact Ave. logo used in the header and footer.

## Contact form
The form posts each enquiry to FormSubmit (formsubmit.co), which emails it on, with no server code. After sending, visitors return to the page with a thank-you message.
FormSubmit asks the receiving inbox to confirm once: the first enquiry triggers an "Activate form" email, and messages are delivered after that link is clicked.

## Editing
Edit `index.html` directly and push to `main`; Vercel redeploys automatically. The previous design is kept in this repository's git history.
