# Testing Summary

This document separates **automated tests** (application logic and generated markup) from **real email-client verification** (manual). Only results backed by evidence are listed as passed.

## 1. Automated tests

### Totals

| Suite | Tool | Tests | Passed | Failed |
|---|---|---|---|---|
| Unit, validation and generation | Node.js built-in test runner (`node --test`), no external packages | 21 | 21 | 0 |
| Browser functional | Test page driving the real UI in Chrome (headless), served from `127.0.0.1` | 19 | 19 | 0 |
| **Total** | | **40** | **40** | **0** |

The unit suite was last re-run on 12 Dec 2026 (21/21 passed). No external test framework or package is installed.

### Unit, validation and generation tests (21)

1. HTML escaping of all special characters
2. URL normalization (adds `https://`, accepts http/https)
3. Rejection of unsafe schemes and malformed URLs (`javascript:`, `data:`, `vbscript:`, `file:`, `blob:`, spaces, quotes, credentials, overlong URLs)
4. Logo URLs require HTTPS
5. Email validation
6. Phone validation and safe `tel:` generation, including extensions
7. Color validation and normalization
8. Demo data validates cleanly and renders all details and links
9. Generated markup uses only email-safe constructs (no script, style, link, SVG, button, form, flex/grid, positioning, animation or unsafe URLs; balanced tables; presentation roles; image alt text and width)
10. CTA buttons are table cells with styled links, and disabling them removes them
11. Hidden and empty optional fields leave no rows or empty cells
12. HTML/JavaScript injection attempts are escaped or rejected
13. Length limits and long names
14. Invalid email, phone, website and logo inputs are reported and left out of the signature
15. An enabled social link or CTA without a URL is flagged
16. Logo options: text logo, image, hidden, divider, contrast-aware text color
17. The plain-text alternative contains only visible details
18. The standalone HTML document wraps the same signature fragment
19. Settings export/import round trip
20. Import rejects malformed, incompatible or unsafe files (14 variants)
21. The sample `signature.html` matches the generator output

### Browser functional tests (19)

1. Demo data loads into the form and preview
2. The preview and HTML source come from the same generator output
3. Editing details updates the preview immediately
4. Brand colors update the preview, and the color picker stays in sync
5. Show switches hide and restore optional rows
6. Social links and CTA buttons can be disabled
7. An invalid email shows a field error and blocks copying
8. A `javascript:` URL and script injection are neutralized in the live page
9. Copy Signature for Outlook writes both `text/html` and `text/plain`
10. A copy failure shows the manual fallback and never reports success
11. Copy HTML Source copies the raw markup
12. Download HTML produces a standalone document
13. Export Settings produces versioned JSON
14. Invalid imports are rejected and current settings are preserved
15. A valid import restores exported settings
16. Settings persist in `localStorage` across reloads
17. Reset asks for confirmation and restores the demo data
18. A broken logo URL shows a preview warning
19. The dark preview toggle changes only the preview background

**Notes**

- These tests stub the browser clipboard and download APIs. They verify application behavior, not the operating-system clipboard or email-client rendering.
- In headless Chrome with virtual time, some runs stopped before finishing, because file reading in the import tests completed late. Every run that finished passed 19/19, and no run ever reported a failed test. Opening the test page in a normal browser window runs it in real time.

### Other automated checks

- The application was opened via `file://` in headless Chrome: it rendered the demo signature with no JavaScript console errors.
- **Demo video recording run (12 Dec 2026, headless Chrome driven by the DevTools Protocol):** the recording used real mouse clicks, typing, slider drags and a real file-chooser upload on the actual application. Results:
  - **Copy Signature for Outlook** reported success, and reading the browser clipboard back confirmed both `text/html` and `text/plain` entries.
  - **Copy HTML Source** reported success.
  - **Download HTML** and **Export Settings** produced real files (`signature-maria-lopez.html`, `signatureflow-settings-maria-lopez.json`).
  - Importing the exported JSON restored the edited settings.
  - The clipboard was headless Chrome's own browser clipboard, not the operating-system clipboard or an email client.
- The layout was checked with screenshots at desktop width (1440 px) and at narrow widths (500 px and 390 px). A narrow-screen overflow found during development was fixed and re-checked.

## 2. Manual application testing

The developer completed manual testing of the generator workflow (form editing, preview, copy and export actions, settings management) and confirmed satisfaction with the application.

## 3. Real email-client verification

| Email client | Status | Evidence |
|---|---|---|
| **Apple Mail (macOS)** | **Demonstrated** | Signature installed in Apple Mail, formatted clipboard copy and paste, composing an email, and sending and receiving a test email |
| **New Outlook for Windows** | Manual testing reported complete by the developer | Individual check results (for example, per-link or dark-mode checks) were not recorded separately |
| **Classic Outlook for Windows** | **Deferred, not tested** | No results; not claimed |
| Outlook on the web | Not documented | — |
| Gmail (web) | Not documented | — |
| Mobile email apps | Not documented | — |

The demonstrated Apple Mail workflow confirms the core claim end to end: the rich HTML clipboard output pastes into a real signature editor as a formatted signature, and it survives sending and receiving.

## 4. Known limitations

| Area | Limitation |
|---|---|
| Classic Outlook | Uses the Word rendering engine: rounded button corners are shown square, and spacing may differ slightly. Not yet tested. |
| Mobile | The two-column signature does not stack on very small screens. Inline-only email HTML cannot rely on media queries. |
| Images | Logos must be on a public HTTPS host. Many clients block remote images until the reader allows them, so alternative text and all text content stay readable. |
| Dark mode | Each client changes colors in its own way. The app's dark preview is only an inspection aid. |
| Clipboard | Browser policies can block clipboard access, especially for pages opened from local files. The app then falls back to manual copy, or it can be served from `localhost`. |
| Storage | Settings are stored per browser and per address (`file://` and `localhost` are kept separately). |
| Updates | An installed signature does not update automatically. The user copies and pastes the new version. |
