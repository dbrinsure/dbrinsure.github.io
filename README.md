# DBR Insurance Agency (`dbrinsure.com`)

Static marketing & lead-capture website for **DBR Insurance Agency** (licensed producer **Devon Rodriguez**), hosted on GitHub Pages with custom domain `dbrinsure.com`.

---

## Current Credentials & Setup
- **Producer Name:** Devon Rodriguez
- **Resident License:** Florida 2-15 (Health, Life & Variable Annuities) — `#G396474`
- **National Producer Number (NPN):** `#22450223`
- **Business Phone:** `(407) 406-7628`
- **Emails:** `devon@dbrinsure.com` / `dbrinsure@gmail.com`
- **Primary Domain:** `https://dbrinsure.com` (GitHub Pages: `dbrinsure.github.io`)
- **Future Recruiting / Downline Domain:** `https://dbrhq.com`
- **Service Area:** Currently licensed in **Florida** (statewide remote + in-person in Orlando / Central Florida)

---

## Immediate To-Do List (Before Launch / Final Polish)

- [ ] **Clean up Florida pill class in `index.html`:**
  - Change `<span class="badge state-pill">Florida</span>` to `<span class="state-pill">Florida</span>` so `.badge` doesn't add extra bottom margin.
- [ ] **Fix form destination email in `index.html`:**
  - Replace `info@dbrinsure.com` (in `#formStatus` text and the `<script>` `mailto:` fallback) with `devon@dbrinsure.com` or `dbrinsure@gmail.com`.
- [ ] **Upgrade Callback Form (`#callbackForm`) from `mailto:` to a real form handler:**
  - `mailto:` relies on the visitor having a local email app configured. Switch to one of the static-site options below (see **Form Upgrade Options**).
- [ ] **Verify `privacy.html` exists and links properly:**
  - Ensure `privacy.html` is live in the repo and matches your TCPA + non-PHI inquiry policy.
- [ ] **Verify `agent-photo.jpg` is uploaded and optimized** in the root folder.
- [ ] **Verify custom domain & HTTPS on GitHub Pages:**
  - Confirm `dbrinsure.com` resolves properly with **Enforce HTTPS** checked in GitHub repo settings.

---

## Form Upgrade Options (Replace `mailto:`)

Your form collects **non-PHI** initial callback info only (Name, Phone, ZIP, Email, Coverage Interest + TCPA consent). Standard form forwarders work well here:

1. **Web3Forms (Recommended — Unlimited Free Submissions):**
   - Get a free Access Key at `https://web3forms.com` tied to `devon@dbrinsure.com` or `dbrinsure@gmail.com`.
   - Point `<form action="https://api.web3forms.com/submit" method="POST">` with `<input type="hidden" name="access_key" value="YOUR_KEY">`.
   - Works natively on GitHub Pages with no backend required.
2. **Formspree (50 Free Submissions / Month):**
   - Create an endpoint (`https://formspree.io/f/YOUR_FORM_ID`) and set `<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">`.
3. **Google Forms / Sheet Logging:**
   - Good if you want leads auto-logged into a spreadsheet, though less custom-branded than your native HTML form.

---

## Future Updates Roadmap

### 1. Forming `DBR Insurance Agency, LLC` & Agency Licensing
Once the LLC is formed and registered with Florida DFS & NIPR:
- [ ] **Update Agency Name:** Change `DBR Insurance Agency` to `DBR Insurance Agency, LLC` in:
  - Footer (`<strong>DBR Insurance Agency, LLC</strong>`)
  - Footer Important Disclosure paragraph
  - TCPA consent label (`from DBR Insurance Agency, LLC`)
  - Copyright line (`© 2026 DBR Insurance Agency, LLC. All rights reserved.`)
  - `privacy.html`
- [ ] **Add Agency License & Agency NPN:**
  - Add `Agency FL License #XXXXXXX • Agency NPN #XXXXXXX` alongside your personal `FL License #G396474 • NPN #22450223` in the footer and disclosure text.
  - Note: Certain states (e.g., CA, TX, NY) require displaying active state license numbers when soliciting residents there.

### 2. Adding Non-Resident States (As NIPR Approves Them)
In `index.html` under `.licensed-states-bar`:
- [ ] Move each approved state out of `<div class="states-group states-group-upcoming">` (`<span class="state-pill-upcoming">State</span>`) and into the active `<div class="states-group">` as `<span class="state-pill">State</span>`.
- [ ] **Planned 15-state expansion list:**
  - Michigan, Ohio, South Carolina, New Mexico, South Dakota, Virginia, Kansas, Iowa, Texas, West Virginia, Maryland, Maine, Washington, Tennessee, Georgia.
- [ ] **Update state-specific copy & Schema when expanding:**
  - Update `<title>`, `<meta name="description">`, `og:title`, `og:description`, and the JSON-LD `areaServed` array in `<head>` once you actively market beyond Florida.
  - Update the footer disclaimer where it currently says `"in your Florida county"` to `"in your state/county"`.

### 3. Captive vs. Independent / Multi-Page & Under-Construction Pages
- [ ] **Captive Period (6-Month USHA Training):**
  - Keep `dbrinsure.com` compliant with captive carrier marketing rules while training (avoid unauthorized carrier logos or unapproved product claims).
  - Once transitioning to independent statewide/multi-state (ACA, Life, Medicare), expand carrier/plan comparisons as approved.
- [ ] **Multi-Page Expansion / "Coming Soon" & Under-Construction Pages:**
  - Create dedicated subpages (e.g., `aca.html`, `medicare.html`, `life.html`, or a clean `coming-soon.html` / `under-construction.html` template using the existing `.section` / `.card` styles) before linking new nav items.
  - If using a temporary Coming Soon / Under Construction page for new sections or `dbrhq.com`, include:
    - Agency name + license badge (`FL License #G396474 • NPN #22450223`)
    - Direct phone CTA `(407) 406-7628`
    - Link back to `index.html`
- [ ] **Recruiting / Downline Site (`dbrhq.com`):**
  - Keep recruiting/agent onboarding separate on `dbrhq.com` so `dbrinsure.com` stays strictly client-focused (and keep social bios/buttons clear so prospects aren't routed to recruiting links).

### 4. Compliance & Operational Reminders
- **No PHI in Web Forms or Standard Email:** Never collect SSNs, DOBs, or medical conditions through `dbrinsure.com` or non-BAA email. Keep sensitive enrollment inside encrypted carrier / Marketplace portals.
- **Medicare / CMS Disclaimer:** Keep the `"We do not offer every plan available in your area..."` TPMO disclaimer intact in the footer whenever Medicare is mentioned on the page.
- **Google Business Profile & Socials:** Keep phone `(407) 406-7628`, `dbrinsure.com`, and Orlando service area consistent across Google Business Profile and Instagram (`Insurance Agent` category).
