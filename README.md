# DBR Insurance Agency — Official Website

Static, mobile-optimized agency website for **Devon Rodriguez | DBR Insurance Agency** (`dbrinsure.com`), hosted on GitHub Pages.

* **FL License:** #G396474
* **NPN:** #22450223
* **Location:** Orlando, FL
* **Contact:** (407) 406-7628 • devon@dbrinsure.com

---

## Site Structure

| File | URL | Purpose |
| :--- | :--- | :--- |
| `index.html` | `dbrinsure.com` | Main landing page with lead capture form (Web3Forms) |
| `card.html` | `dbrinsure.com/card` | Digital business card with QR code, socials, and one-tap `.vcf` download |
| `states.html` | `dbrinsure.com/states` | Active and expanding state license directory |
| `thank-you.html` | `dbrinsure.com/thank-you` | Post-submission confirmation page |
| `privacy.html` | `dbrinsure.com/privacy` | Privacy policy and disclosures |
| `404.html` | *(automatic)* | Branded fallback page for broken/mistyped links |
| `style.css` | — | Shared design system, colors, and responsive layout |
| `agent-photo.jpg` | — | Compressed headshot used on the site and embedded into `.vcf` |
| `sitemap.xml` | `dbrinsure.com/sitemap.xml` | Search engine sitemap (excludes `noindex` pages) |
| `robots.txt` | `dbrinsure.com/robots.txt` | Crawler instructions |
| `CNAME` | — | Custom domain configuration (`dbrinsure.com`) |

---

## Maintenance Notes

### Adding a New Licensed State
1. **`states.html`:** Copy the commented `<tr>` template inside the **Active Licenses** table, fill in the state name and license number, and commit.
2. **`index.html`:** Add `<span class="state-pill">State Name</span>` inside `.states-pills-wrap`.

### Updating Contact Info or Socials
* Update phone, email, or social profile URLs in **`card.html`** (both the on-page buttons and the `vcardLines` array inside the `.vcf` script).

### Updating the Headshot
* Replace **`agent-photo.jpg`** with a compressed JPG (under ~120 KB) to keep mobile load times fast and ensure the `.vcf` auto-resizer works smoothly.

### Sitemap
* Update the `<lastmod>` date in **`sitemap.xml`** whenever you make major updates to `index.html`, `states.html`, or `privacy.html`.
