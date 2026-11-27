# Recrulyx website

Static website for Recrulyx (Home, Services, How we work, Candidates, Contact). Plain HTML and CSS, no build step.

Hosted on Cloudflare (Workers static assets). The site files are in `public/`; `wrangler.jsonc` tells Cloudflare to serve that folder. Every push to `main` redeploys the site.

The contact form opens the visitor's email app. Set the enquiries address in `public/contact.html` (`data-email` on the form).
