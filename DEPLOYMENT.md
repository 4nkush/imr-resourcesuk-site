# IMR Resources UK deployment checklist

Domain: `imr-resourcesuk.com`

## Files to upload

Upload everything inside this folder:

- `index.html`
- `styles.css`
- `assets/industrial-resources-hero.png`
- `assets/imr-logo.svg`

The upload root should be the public website folder, often called `public_html`,
`htdocs`, `www`, or the site root in the hosting dashboard.

## Current website details

- Company: IMR Resources UK
- Products: Bitumen, Sulphur, Urea
- Phone: `+44 7771 516442`
- Email: `m@imr-resourcesuk.com`
- Address: `63 Dennis Lane, Stanmore, HA7 4JU, UK`

## Live deployment

- Host: GitHub Pages
- Repository: `https://github.com/4nkush/imr-resourcesuk-site`
- Live URL: `https://imr-resourcesuk.com/`
- DNS provider: 123-reg / domaincontrol nameservers
- Root `A` records:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- `www` CNAME: `4nkush.github.io.`
- GitHub Pages custom domain: `imr-resourcesuk.com`
- HTTPS: enable **Enforce HTTPS** in GitHub Pages after GitHub finishes issuing the certificate.

## HTTPS fix

The site files use relative asset paths, so there should be no mixed-content issue.
If `https://imr-resourcesuk.com` shows a certificate-name error, the domain is
reaching GitHub Pages but GitHub has not attached the custom-domain certificate yet.

1. In GitHub, open the repository settings.
2. Go to **Pages**.
3. Confirm **Custom domain** is `imr-resourcesuk.com`.
4. Wait for the DNS/certificate check to pass.
5. Turn on **Enforce HTTPS**.
6. Re-test:
   - `https://imr-resourcesuk.com`
   - `https://www.imr-resourcesuk.com`

## 123-reg / hosting steps

1. Log in to 123-reg.
2. Open the domain `imr-resourcesuk.com`.
3. Confirm whether hosting is already attached.
4. If using 123-reg hosting, upload the files above to the website root.
5. If using another host, point the DNS records to that host.
6. Enable SSL/HTTPS after the files are live.
7. Test both:
   - `https://imr-resourcesuk.com`
   - `https://www.imr-resourcesuk.com`

## Before launch

- Confirm the email account `m@imr-resourcesuk.com` exists and receives mail.
- Confirm whether registered company details need to be shown.
- Add privacy/cookie policy if analytics, tracking, or advanced forms are added.
