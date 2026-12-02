# Cookie consent test page

A static dummy website for practising cookie consent tests (Google Tag Manager, GA4, CookieYes).
It contains no real content, and its form sends nothing.

Before use, replace `GTM-XXXXXXX` in every `index.html` with your own Google Tag Manager container ID.

Pages:
- `/` home
- `/patients/phase-12-trial-in-lupus/` trial page
- `/contact/` contact page with a test form, a test button and an unrelated button
- `/join-our-crew/` careers page

Every page has a footer "Cookie Settings" link (class `cky-banner-element`) that should reopen the CookieYes banner.
