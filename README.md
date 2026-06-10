# Big Talk: bigtalk.au website

An optimised static rebuild of Grant Bignell's website (replicating the current Go High Level site), ready to host on Netlify via GitHub.

## Pages (four-page structure)
- `index.html`: **Home**: hero ("Create Big Change with a Big Talk"), services overview, Between the 20's highlight, testimonials, CTA
- `about.html`: **About** Grant
- `services.html`: **Services**: Group Workshops, Between the 20's (+pricing), Individual Wellbeing Coaching (+pricing), Athletic Skills
- `contact.html`: **Contact**: enquiry form (Netlify Forms) + booking + details
- `between-the-20s.html`: Between the 20's detail page (linked from Services/Home, not in main nav)
- `testimonials.html`: All testimonials (linked from Home/footer, not in main nav)
- `thanks.html`: Enquiry form success page
- `404.html`: Not-found page
- `styles.css`: Shared design system (matched to current bigtalk.au: blue/navy/Inter)

No build step: it's plain HTML/CSS.

## Run locally
Just open `index.html` in a browser, or serve it:
```bash
cd website
python3 -m http.server 8080   # then visit http://localhost:8080
```

## Deploy to Netlify (via GitHub)
1. Put this `website/` folder in its own Git repo (e.g. `bigtalk-website`).
2. Push to GitHub.
3. In Netlify: **Add new site → Import an existing project → GitHub →** pick the repo.
4. No build command needed; publish directory is the repo root (set in `netlify.toml`).
5. Deploy. Then point the **bigtalk.au** domain at this Netlify site (Domain settings).

## Notes
- **Booking:** all "Book a call" buttons point to Grant's Calendly: `https://calendly.com/g-bignell25/big-talk-planning-session`.
- **Enquiry form:** wired for **Netlify Forms** (`data-netlify="true"`). Submissions appear in the Netlify dashboard once deployed; set up an email notification under Forms → Settings.
- **Images:** currently hotlinked from the old Go High Level CDN so the rebuild matches the existing site. Recommended next step: download and re-host them in an `assets/` folder so the site doesn't depend on the old host.
- **Footer legal links:** the old site's Privacy/Terms linked to `example.com` placeholders: they've been removed here. Add real Privacy/Terms pages before going fully live.
