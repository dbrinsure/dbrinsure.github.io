# DBR Insurance Agency (`dbrinsure.com`)

Static, mobile-responsive lead-capture website for **DBR Insurance Agency** (Devon Rodriguez — Orlando, FL • FL License #G396474 • NPN #22450223), hosted on GitHub Pages with a custom Namecheap domain.

---

## Current Architecture & Setup

* **Hosting & Domain:** GitHub Pages (`dbrinsure.github.io`) connected to `dbrinsure.com` via Namecheap DNS with HTTPS enforced.
* **Lead Capture:** Inline AJAX form powered by **Web3Forms** (Access Key: `9af18065-d6b1-44ab-ba81-44a50f534913`) with invisible honeypot spam protection (`botcheck`), TCPA consent checkbox, and hidden `lead_source: "dbrinsure warm web lead"` tracking.
* **Page Swapping Workflow:**
  * `index.html` — Active live homepage (currently configured for Private Health, Self-Employed/1099, Bridge/Gap, Life, Dental/Vision, and Supplemental coverage).
  * `index-aca.html` — Standby ACA Marketplace & Medicare homepage (rename to `index.html` to switch back for Open Enrollment or independent ACA focus).
  * `privacy.html` — Standalone Privacy Policy linked in the footer and TCPA disclosure.
* **Shared Assets & SEO:** Both homepage versions share `style.css` and `agent-photo.jpg`, and include `InsuranceAgency` JSON-LD schema with `sameAs` links to Instagram, Facebook, and LinkedIn.

---

## Remaining Pre-Launch / Immediate Checks

- [ ] **Web3Forms Dashboard:** Confirm **hCaptcha** is toggled **OFF** for key `9af18065-d6b1-44ab-ba81-44a50f534913` so 1-click submissions go through without image puzzles.
- [ ] **Inbox Deliverability:** Verify `noreply@web3forms.com` is saved to contacts / filtered out of Spam so lead alerts arrive in Primary immediately.
- [ ] **USHA Compliance Review:** Submit `https://dbrinsure.com` to USHA field marketing/compliance if required by your regional office before running paid traffic.

---

## Active Licensing & Agency Updates (As Approved)

- [ ] **Update Approved States:** As NIPR approves non-resident licenses, move each state `<span>` out of `.states-group-upcoming` ("Expanding Soon") into `.states-group` ("Currently Licensed In") and change its class from `state-pill-upcoming` to `state-pill` in both `index.html` and `index-aca.html` (and add to `"areaServed"` in JSON-LD).
- [ ] **Activate LLC Branding:** Once DBR Insurance Agency LLC entity licensing/E&O is finalized, update display names to **DBR Insurance Agency LLC** and add the agency license/NPN alongside Devon's individual credentials.
- [ ] **Google Business Profile:** Set up and verify a Google Business Profile for **DBR Insurance Agency** in Orlando, FL, linking `https://dbrinsure.com` and collecting real client reviews to replace placeholder review cards.

---

## Future Scaling Upgrades (When Volume Justifies)

- [ ] **CRM & Automated SMS Speed-to-Lead:** Point the `#callbackForm` POST endpoint to a CRM webhook (e.g., GoHighLevel, Ringy, or AgencyBloc) to trigger instant automated text follow-ups when ad/lead volume grows.
- [ ] **Post-Contact Calendar Link:** Add a private Calendly or Google Calendar appointment link for follow-up texts/emails after initial phone qualification (keep the homepage itself as a low-friction callback form).
- [ ] **Digital Business Card (`card.html`):** Build a lightweight mobile-first page (`dbrinsure.com/card`) with a one-tap `.vcf` contact download, call/text buttons, and FL DFS license verification link for QR codes and networking.
- [ ] **Multi-State Directory (`states.html`):** Add a dedicated state licensing table once active non-resident licenses exceed ~10–15 states.
- [ ] **Self-Service Quoting (`index-aca.html`):** Add a direct HealthSherpa agent shopping link if switching back to ACA Marketplace enrollment.
- [ ] **Recruiting Separation (`dbrhq.com`):** Keep all agent recruiting, downline training, and startup guides strictly on `dbrhq.com` so `dbrinsure.com` remains 100% consumer-facing.
