# Meridian Data website

Static site for Netlify. No build step.

## Contents
- `index.html` – the whole site. Pages switch by URL hash:
  `#home`, `#who-we-work-with`, `#our-approach`, `#responsible-data`, `#contact`
- `thank-you.html` – confirmation page (used if a visitor has JavaScript turned off)
- `assets/london-skyline.jpg` – hero and page-header photo
- `favicon.svg`, `robots.txt`

## Deploy to Netlify
1. Unzip, then drag the `meridian-data` folder onto https://app.netlify.com/drop
   (or connect a Git repo with this folder as the publish directory).
2. In the Netlify site: **Forms → Enable form detection**, then redeploy once.
   Form detection is off by default on new sites, and Netlify only finds the form
   when it scans a deploy.
3. A form named **enquiry** should appear under **Forms**. Submissions are stored there.
4. Email alerts: **Site configuration → Notifications → Emails and webhooks →
   Form submission notifications → Add notification → Email notification**,
   form `enquiry`, address `info@meridiandata.biz`.
5. Send a test enquiry from the live site and check it appears under Forms.

## How the form works
- Fields captured: name, role, org, email, sector, message, consent.
- Spam protection: a hidden honeypot field (`company-website`) plus Netlify's built-in
  spam filtering. Flagged submissions appear under Forms → Spam.
- With JavaScript on, the form posts in the background and shows a thank-you message
  in place. With JavaScript off, it posts normally and lands on `thank-you.html`.

- The form only sends from `meridiandata.biz` (and `www.`) or a `*.netlify.app` address.
  Anywhere else it shows a preview notice. To use another domain, edit the `PREVIEW` line
  in the script at the bottom of `index.html`.

## Contact
info@meridiandata.biz appears on the Contact page, under the form and in the footer.

## Still to add before launch
- Privacy notice (the form collects personal data: name, email, role)
- Company registration details in the footer
