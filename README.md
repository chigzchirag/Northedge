# NorthEdge4K visual edition

React + Vite + GSAP + Lenis.

## Run

```bash
npm install
npm run dev
npm run build
```

Deploy to Vercel as a Vite project. The build output is `dist`. All image assets are local WebP files under `public/images`. The supplied NorthEdge dark logo is used in header and footer. Hero, sports and international imagery are crops from the supplied design reference, not separate original photographs; replace with licensed standalone images before production. Featured platform tiles use styled text, not official logo assets.

Set `VITE_WHATSAPP_PHONE` to the full international phone number without punctuation and `VITE_CURRENCY` to CAD or USD. Without a number, the supplied WhatsApp short link opens and the enquiry is copied for manual pasting. Email opens a mailto draft. No backend, payment processing or live availability is included. Confirm content rights, channel availability, prices and terms before publishing. Dependencies could not be installed in this environment; build and browser testing were not completed.
