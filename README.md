# SignatureFlow Pro

**Professional HTML Email Signature Generator**

A browser-based solution for generating reusable, customizable HTML email signatures designed for Microsoft Outlook and other email clients.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Microsoft Outlook](https://img.shields.io/badge/Target-Microsoft%20Outlook-0078D4)
![Automated tests](https://img.shields.io/badge/Automated%20tests-40%20passed-2E7D32)
![Portfolio demo](https://img.shields.io/badge/Status-Portfolio%20demonstration-6E7781)

> **Portfolio demonstration.** SignatureFlow Pro is a working portfolio solution I developed independently to address a real-world business requirement. It is not a commissioned or paid client engagement. All names, phone numbers, addresses and links shown are fictional (ABC Logistics LLC, `555` numbers, `example.com`).
> The full application source code is kept private. This repository contains documentation, screenshots and demo material only.

---

## Demonstration video

### Watch the Complete Demo - Personally Narrated

[![SignatureFlow Pro: Complete Demo, personally narrated](assets/video-posters/signatureflowpro-demo-poster.png)](https://github.com/gssp51/SignatureFlowPro-Portfolio/releases/download/v1.0.0/SignatureFlowPro-Complete-Demo-Final.mp4)

A captioned recording of the **working application**, narrated in my own voice. I walk through the business requirement, the client-side architecture, email-compatible HTML, the rich HTML clipboard, validation, JSON import/export and the testing behind each feature.

- About **3 minutes 24 seconds**, Full HD 1080p, MP4 (12.8 MB)
- Narration: the developer's own recorded voice, not AI-generated
- **[Download / watch the narrated demo (MP4)](https://github.com/gssp51/SignatureFlowPro-Portfolio/releases/download/v1.0.0/SignatureFlowPro-Complete-Demo-Final.mp4)**

### Alternative Demo - Captions Only

The same application footage with on-screen captions and no audio: about 2 minutes 17 seconds, 1080p, MP4 (5.4 MB).
**[Download / watch the captions-only demo (MP4)](https://github.com/gssp51/SignatureFlowPro-Portfolio/releases/download/v1.0.0/SignatureFlowPro-Demo.mp4)**

Both videos are attached to the [v1.0.0 release](https://github.com/gssp51/SignatureFlowPro-Portfolio/releases/tag/v1.0.0). Clicking a link downloads the MP4 file to play in any video player. Narration outline: [docs/Personal-Voice-Narration-Script.md](docs/Personal-Voice-Narration-Script.md). All data shown is fictional; the videos contain no email-client footage.

---

## Contents

- [Demonstration video](#demonstration-video)
- [Overview](#overview)
- [Business problem and solution](#business-problem-and-solution)
- [Key features](#key-features)
- [Screenshots](#screenshots)
- [Workflow](#workflow)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Technical design decisions](#technical-design-decisions)
- [Outlook compatibility approach](#outlook-compatibility-approach)
- [Validation and security](#validation-and-security)
- [Testing](#testing)
- [Known limitations](#known-limitations)
- [Business benefits](#business-benefits)
- [Source code availability](#source-code-availability)
- [Developer](#developer)

---

## Overview

SignatureFlow Pro turns a form into a professional HTML email signature. A user enters employee and company details, picks brand colors, adds social links and call-to-action buttons, and sees the signature update instantly. One click copies the **formatted** signature, ready to paste into the Outlook signature editor.

It is a single-page, client-side application: no server, database, account or installation is required. It opens directly in Chrome or Edge.

## Business problem and solution

Businesses want consistent, branded email signatures with clickable contact details, social links and call-to-action buttons. Hand-coded HTML signatures are fragile:

- Small changes, such as a new job title, phone number or campaign link, often need a developer.
- Email clients, especially Microsoft Outlook, support only a limited, older subset of HTML and CSS.
- Pasting raw HTML code into Outlook does not produce a formatted signature.

**Solution:** SignatureFlow Pro gives non-technical users a reusable visual editor. They change the fields, review the preview and copy the result, without editing any HTML.

## Key features

| Area | What it does |
|---|---|
| Employee and company information | Name, job title, department, company, office and mobile phone, email, website and address |
| Optional field visibility | A **Show** switch on every optional line; hidden or empty lines are removed without leaving gaps |
| Contact links | Clickable `tel:`, `mailto:` and website links are generated automatically |
| Company logo | HTTPS logo URL, alternative text and width (40–240 px); a text-based logo is built from the company name when no image is set; the preview warns about broken image URLs |
| Brand colors | Primary, secondary and text colors, using a color picker or hex values |
| Social media links | LinkedIn, Facebook, Instagram, X/Twitter and YouTube, as email-safe text links |
| Call-to-action buttons | Two independently configurable buttons (text, URL, background and text color) |
| Live preview | Updates as you type, with a light/dark background toggle for inspection |
| Copy Signature for Outlook | Copies formatted rich HTML plus a plain-text version to the clipboard |
| Copy HTML Source | Copies the raw HTML code for developers or other tools |
| Download HTML | Saves a standalone `.html` signature file |
| Settings persistence | Saves automatically in the browser (`localStorage`) |
| Import / export | Versioned JSON settings files, validated before they are applied |
| Validation | Field-level messages; invalid values are left out of the signature until corrected |
| Reset | Restores the fictional demo data after confirmation |
| Installation help | In-app steps for New Outlook, plus a full installation guide |

More detail: [docs/Features.md](docs/Features.md)

## Screenshots

All screenshots show the real application running in Chrome with the fictional ABC Logistics demo data.

**Application overview:** the settings form (left) and the live preview with copy and export actions (right).

<img src="assets/screenshots/01-application-overview.png" alt="SignatureFlow Pro application overview" width="900">

**Live signature preview:** the generated table-based signature with a text logo, contact links, social links and two call-to-action buttons.

<img src="assets/screenshots/02-live-signature-preview.png" alt="Live signature preview" width="700">

| Branding customization | Social media links |
|---|---|
| <img src="assets/screenshots/03-branding-customization.png" alt="Branding settings" width="440"> | <img src="assets/screenshots/04-social-media-links.png" alt="Social media link settings" width="440"> |
| Logo URL, alternative text, logo width, divider and brand colors. | Per-network switches; only enabled links with a valid URL appear. |

| Call-to-action buttons | Responsive layout (390 px) |
|---|---|
| <img src="assets/screenshots/05-cta-buttons.png" alt="Call-to-action button settings" width="440"> | <img src="assets/screenshots/09-mobile-preview.png" alt="Generator on a narrow screen" width="220"> |
| Two configurable buttons with their own text, URL and colors. | The generator stacks vertically on narrow screens. |

## Workflow

1. **Enter employee and company details**: name, title, department, company and contact information.
2. **Customize branding**: logo, logo width, divider and brand colors.
3. **Configure links and CTA buttons**: social networks and up to two call-to-action buttons.
4. **Review the live preview**: every change appears immediately, and invalid fields are highlighted.
5. **Copy formatted HTML**: click **Copy Signature for Outlook**.
6. **Paste into the email client's signature editor**: in New Outlook, *Settings > Accounts > Signatures*, then `Ctrl+V`.
7. **Save the signature** and optionally set it as the default.
8. **Send and verify a real email**: check the layout, images and every link in the received message.

> Changing the generator settings does **not** update a signature that is already installed in Outlook. To update it, copy the signature again and replace the existing signature content in the email client.

Installation guide: [docs/Outlook-Installation-Guide.md](docs/Outlook-Installation-Guide.md)

## Technology stack

| Area | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript (no frameworks, no build step) |
| Architecture | Client-side browser application; reusable signature-generation module; no backend, no database, no required hosting |
| Browser APIs | Clipboard API with `ClipboardItem` (`text/html` + `text/plain`), selection-based copy fallback, `localStorage`, `Blob` downloads, JSON import/export, HTML file generation |
| Email compatibility | Presentation tables, inline CSS, email-safe fonts (Arial/Helvetica), styled hyperlinks, `bgcolor` and padding fallbacks for Outlook, image alt text and explicit widths |
| Testing | Node.js built-in test runner (`node:test`), browser functional tests in Chrome, manual email-client testing |

## Architecture

```mermaid
flowchart TD
    UI["User interface<br/>form, preview and actions"] --> VAL["Input validation<br/>escaping, URL, email, phone, color, length"]
    VAL --> GEN["Signature generation engine<br/>one shared template"]
    GEN --> PREV["Live preview"]
    GEN --> CLIP["Rich HTML clipboard<br/>text/html + text/plain"]
    GEN --> EXP["HTML export<br/>standalone .html file"]
    GEN --> TXT["Plain text output"]
    UI <--> LS[("Browser localStorage<br/>auto-save and restore")]
    UI --> JOUT["JSON settings export"]
    JIN["JSON settings import"] --> CHK["Structure and value validation"]
    CHK --> UI
```

- A single generation function feeds the preview, both clipboard actions and the HTML download, so what you see is what you copy.
- The validation and generation logic has no DOM dependency. The same module runs in the browser and in the automated tests.
- Imported files are checked against the settings schema (version, structure, types and values) before anything changes.

Details: [docs/Architecture.md](docs/Architecture.md)

## Technical design decisions

- **Vanilla JavaScript, no build step.** The tool opens straight from a file or any static host, with nothing to install or maintain.
- **One reusable generation engine.** Preview, clipboard, HTML source and download all come from the same function, so they can never drift apart.
- **DOM-free core logic.** Validation and generation run unchanged in the browser and in Node.js tests.
- **Client-side only.** No server or database means no hosting cost and no personal data leaving the browser.
- **Versioned JSON settings.** Exported files carry a schema version, so imports can be checked before they are applied.

## Outlook compatibility approach

Email clients, Microsoft Outlook in particular, support only a limited subset of HTML and CSS, so the generated signature avoids modern layout techniques:

- Layout uses `role="presentation"` tables, not flexbox, grid or positioned elements.
- All styles are inline; there are no `<style>` blocks, classes or external stylesheets.
- Fonts are email-safe (Arial, Helvetica, sans-serif).
- Call-to-action buttons are table cells with `bgcolor` and a styled link, not HTML `<button>` elements, so they stay clickable links if styling is removed.
- Images have explicit widths and alternative text; a text logo is used when no image URL is set.
- **Copy Signature for Outlook** places formatted `text/html` and `text/plain` on the clipboard, so pasting into the signature editor gives a formatted signature rather than raw code.

New Outlook for Windows was the primary target. Rendering can still differ between email clients and versions.

## Validation and security

- **Client-side only:** all data stays in the browser. No server-side processing, analytics, tracking or external AI services are used.
- **Safe output:** every user value is HTML-escaped before it is placed in the signature, so typed HTML or scripts are shown as text and never run.
- **URL validation:** only `http://` and `https://` links are accepted (logos require `https://`). `javascript:`, `data:`, `vbscript:`, `file:` and `blob:` URLs are rejected.
- **Field validation:** email, phone, color and length checks; invalid values are excluded from the signature.
- **Import validation:** JSON settings are parsed (never executed) and checked for version, structure, types and values. Rejected files leave the current settings unchanged.
- **Browser-local settings:** settings are stored only in the user's own browser (`localStorage`), and can be exported to a file.
- **External images:** a logo hosted on another server is requested from that host when the preview or a received email displays it.

These measures reduce common risks. They are not a formal security certification.

## Testing

| Type | Scope | Result |
|---|---|---|
| Unit and validation tests (Node.js `node:test`) | Escaping, URL/email/phone/color validation, email-safe markup rules, hidden-field handling, injection attempts, import/export validation | **21 passed**, 0 failed (re-run 12 Dec 2026) |
| Browser functional tests (Chrome) | Live preview, field toggles, validation messages, clipboard formats and fallback, HTML download, settings export/import, `localStorage`, reset, broken-logo warning | **19 passed**, 0 failed |
| Manual application testing | Full generator workflow | Completed by the developer |
| Real email-client verification | Apple Mail: signature installation, formatted clipboard paste, composing, and sending and receiving a test email | Demonstrated by the developer |
| Real email-client verification | New Outlook for Windows | Manual testing reported complete by the developer; individual results not recorded |
| Real email-client verification | Classic Outlook for Windows | Deferred; not tested |

Automated tests check the application logic and generated markup in Node.js and Chrome. They stub the clipboard and downloads, so they do not prove email-client rendering; that was checked separately by hand in real email clients. Results for individual email clients are listed in [docs/Testing-Summary.md](docs/Testing-Summary.md).

## Known limitations

- Rounded button corners are not supported in Classic Outlook (Word rendering engine); buttons stay colored and clickable.
- The two-column signature does not stack on very small phone screens. Inline-only email HTML cannot rely on media queries.
- Logos must be hosted at a public HTTPS URL, and some clients block remote images by default. Alternative text keeps the signature readable.
- Each email client applies its own dark mode; the in-app dark preview is only an approximation.
- Pixel-identical rendering across all email clients is not claimed.
- Settings are stored per browser; there is no shared team library or central administration.

## Business benefits

- **Consistent branding:** every employee gets the same approved layout, colors and links.
- **No developer needed for routine changes:** staff update titles, phone numbers or campaign links themselves.
- **Fewer broken signatures:** validation stops invalid emails, phone numbers and unsafe links before they reach the signature.
- **No infrastructure:** no server, database or license costs; settings can be shared as a JSON file.
- **Maintainable:** one generation engine and 40 automated tests make changes safer.

## Source code availability

This is a **public portfolio demonstration repository**. The complete working application source code is kept private and is not included here. No open-source license is granted.

A live demonstration of the working application, or a code walkthrough, can be arranged on request.

Hosting a public demo (for example, with GitHub Pages) is a possible future option that would need separate owner approval. It is not enabled.

## Developer

**Gopal Shah**, Senior Full Stack Developer

Over 10 years of software development experience building enterprise web and mobile applications.

**Technical expertise:** ASP.NET Core · ASP.NET MVC · C# · REST Web APIs · Microsoft SQL Server · React Native · JavaScript · HTML5 and CSS3

**More portfolio projects**

- [FieldOps Pro](https://github.com/gssp51/FieldOpsPro-Portfolio)
- [PayFlow Pro](https://github.com/gssp51/PayFlowPro-Portfolio)

GitHub: [github.com/gssp51](https://github.com/gssp51)

<sub>Developed with AI-assisted tooling (Claude Code) under developer direction. Requirements, design decisions, review and testing were done by the developer. The demo narration is the developer's own recorded voice.</sub>
