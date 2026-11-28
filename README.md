# STARK TECH DYNAMICS — Official Website

Premium, responsive static website for STARK TECH DYNAMICS — **SOLUTIONS BEYOND IMAGINATION**.

## Site structure
- `index.html` — company overview, capabilities, approach and collaboration pathways
- `capabilities.html` — engineering services
- `projects.html` — selected portfolio and project gallery
- `rnd-process.html` — design-thinking and engineering development process
- `about.html` — founder profile, documented milestones and company vision
- `contact.html` — project enquiry form
- `launch.html` — optional standalone cinematic launch experience; not linked from the normal visitor navigation

## Assets and code
- `assets/styles.css` — shared responsive styles
- `assets/motion.js` — navigation and progressive reveal behaviour
- `assets/` — approved company and project imagery

## Search visibility
- `sitemap.xml` lists the six public-facing pages.
- `robots.txt` allows normal crawling and excludes the optional launch module.
- Each public page has a page-specific title, description, canonical URL and social metadata.
- The homepage includes Organization structured data using the published company contact details.

## Enquiry form and privacy
The contact form posts to the configured Google Apps Script endpoint. Confirm the spreadsheet access, notification delivery, retention practices and consent wording before collecting live enquiries. Publish a privacy notice that accurately describes the data collected, purpose, storage, access, retention and contact route. Do not claim privacy or security controls that have not been implemented and reviewed.

## Deployment
The repository is configured as a static site. Confirm the Cloudflare project’s production branch and build settings in the Cloudflare dashboard. For a root-served static site, the output directory should point to the repository root and no build command is required. A GitHub commit alone does not prove that production deployment completed; verify the latest deployment and test the live URL.

## Publishing discipline
Only publish verified project descriptions, milestones, certifications, client references, performance data and partnerships. Keep NDA-restricted project material confidential. A prototype should not be described as certified or production-ready unless that status is documented.
