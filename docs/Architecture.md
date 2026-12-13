# Architecture

SignatureFlow Pro is a static, client-side web application. It has no backend, database, build step or third-party runtime dependency. It opens directly from disk in Chrome or Edge, and can optionally be served from `localhost`.

> The application source code is private. This document describes its design; it does not reproduce the code.

## File organization

| File | Responsibility |
|---|---|
| `index.html` | Accessible form (labeled controls, grouped sections), preview panel, action buttons, installation steps |
| `styles.css` | Interface styling only. It is never used in a generated signature. |
| `app.js` | **Part 1, signature core:** settings schema, demo data, validation, HTML/plain-text/document generation, JSON import/export. It has no DOM dependency. **Part 2, browser UI:** form binding, preview, clipboard, downloads, storage. |
| `signature.html` | Sample output, regenerated from the demo data by the same core |
| `tests/` | Node.js unit tests, browser functional tests, sample generator |

The core module exports itself to Node.js (`module.exports`) or to the browser (`window.SignatureCore`), so the browser and the tests run the same validation and generation code.

## Data flow

```mermaid
flowchart LR
    FORM["Form inputs<br/>data-path bindings"] -->|input / change events| READ["readForm()<br/>raw settings object"]
    READ --> VALID["validateSettings()<br/>clean settings + field errors"]
    VALID --> ERR["Field error messages<br/>aria-invalid, summary banner"]
    VALID --> GEN["generateSignatureHtml()"]
    GEN --> PREV["Live preview"]
    GEN --> SRC["HTML source panel"]
    GEN --> COPY["Copy actions"]
    GEN --> DOC["generateDocument()<br/>Download HTML"]
    VALID --> PLAIN["generatePlainText()<br/>clipboard text/plain"]
    READ -->|debounced 300 ms| LS[("localStorage")]
```

1. Each form control declares the settings field it maps to with a `data-path` attribute (for example `employee.email` or `cta.0.bgColor`). This keeps the form and the settings schema in step without per-field code.
2. On every `input` or `change` event, the UI reads the whole form into a **raw settings object**.
3. `validateSettings()` returns two things:
   - **clean settings**, where invalid values are blanked and invalid colors fall back to the defaults;
   - a map of **field errors**, shown next to each field.
4. The clean settings are passed to the generator. Its output goes to the preview, the source panel, the clipboard and the download, so there is only ever **one template**.
5. The raw settings are saved to `localStorage` shortly after typing stops (300 ms debounce).

## Settings schema

The schema is versioned (`schemaVersion: 1`) and has these sections:

- `employee`: name, title, department, company, phones, email, website, address
- `visibility`: one boolean per optional field
- `branding`: logo URL, alt text, logo width, logo and divider switches, three colors
- `social`: `{ enabled, url }` for five networks
- `cta`: an array of exactly two `{ enabled, text, url, bgColor, textColor }`

The demo data itself serves as the schema template. Structure checks walk it to confirm that every key exists with the expected type (string, boolean, number or fixed-length array).

## Validation rules

| Input | Rule |
|---|---|
| Text fields | Control characters removed; length limits (100 characters for names and titles, 200 for the address, 40 for button text); full name required |
| Website, social, CTA URLs | `http`/`https` only; `https://` added when the scheme is missing; must parse as a URL with a full host name; no spaces, quotes or embedded credentials; max 500 characters |
| Logo URL | Same rules, but **HTTPS only**; local paths, `blob:` and `data:` are rejected |
| Email | Practical pattern check, max 254 characters, generates `mailto:` |
| Phone | 7–15 digits in common formats with an optional extension, generates `tel:+12025550142;ext=25` |
| Colors | `#RGB` or `#RRGGBB`, normalized to uppercase six-digit hex |
| Logo width | Whole number from 40 to 240 px |
| Enabled social link or CTA | Must have a URL (and button text) |

If any field has an error, the copy, download and export actions stop and show a message instead of producing incomplete output.

## Signature generation

The generator builds a compact two-column layout:

```
┌──────────────┬─────────────────────────────────────────────┐
│  Logo image  │ Name                                         │
│  or text     │ Job title | Department                       │
│  logo        │ Company                                      │
│              │ Office / Mobile / Email / Web / Address      │
│              │ LinkedIn | Facebook | X                      │
│              │ [ Request a Quote ] [ Visit Our Website ]    │
└──────────────┴─────────────────────────────────────────────┘
```

Email-compatibility decisions:

- **Tables only**: every table has `role="presentation" cellpadding="0" cellspacing="0" border="0"`, and nesting is kept to a minimum.
- **Inline CSS only**: there are no `<style>` blocks, classes, external stylesheets or web fonts. The font stack is `Arial, Helvetica, sans-serif`.
- **No gaps:** rows are only emitted for visible, valid values. Spacing between groups is added to the first row of the next group, so hidden fields never leave blank space.
- **Divider:** a `border-left` on the details cell, which Outlook supports.
- **Logo:** an `<img>` with an HTTPS `src`, `alt`, a `width` attribute and inline width, and `display:block`. It links to the company website when one is shown. Without an image URL, the logo is a table cell with a `bgcolor` and the company name as text. Its text color (white or near-black) is chosen from the background brightness so it stays readable.
- **CTA buttons:** a styled link inside a table cell that has both a `bgcolor` attribute and `background-color`, with padding on the cell. This is the pattern Classic Outlook's Word engine supports best. If styling is removed, the button is still a readable, clickable link. The `<button>` element is never used.
- **Excluded from output:** JavaScript, forms, SVG, flexbox, grid, positioning, animation and `data:`, `blob:` or `file:` URLs. Automated tests enforce this.

Example of generated CTA markup (output, demo data):

```html
<td align="center" bgcolor="#0B2545" style="background-color:#0B2545;border-radius:4px;padding:8px 16px;mso-padding-alt:8px 16px;">
  <a href="https://www.example.com/quote" target="_blank" style="font-family:Arial, Helvetica, sans-serif;font-size:13px;line-height:16px;font-weight:bold;color:#FFFFFF;text-decoration:none;display:inline-block;">Request a Quote</a>
</td>
```

Every value is passed through an HTML-escaping function (`& < > " '`) when it is written into text or attributes.

## Clipboard handling

| Action | Primary method | Fallback | Final fallback |
|---|---|---|---|
| Copy Signature for Outlook | `navigator.clipboard.write()` with a `ClipboardItem` holding `text/html` and `text/plain` blobs | Renders the HTML off-screen, selects it, runs `document.execCommand('copy')` | Shows manual instructions and selects the preview so the user can press `Ctrl+C` |
| Copy HTML Source | `navigator.clipboard.writeText()` | Hidden textarea + `execCommand('copy')` | Opens and selects the HTML source panel |

A success message is shown only after the browser confirms the copy. When a copy fails, the app says so. Pasting into Outlook is a manual step, and the app never claims it succeeded.

## Settings persistence and portability

- **localStorage:** storage availability is checked once at startup. If storage is blocked, the UI explains that changes will not be remembered and suggests exporting. Stored data is structure-checked before use; incompatible data falls back to the demo data.
- **Export:** a JSON file with `app`, `schemaVersion`, `exportedAt` and the schema sections. Unknown keys are not written.
- **Import:** limited to 100 KB. The file is read as text and parsed with `JSON.parse` (it is never executed). It must pass the structure check and then the full value validation. On any failure the current settings stay untouched, and the first few problems are listed.
- **Reset:** asks for confirmation, then restores the fictional demo data.

## Browser events

| Event | Handling |
|---|---|
| `input` / `change` on the form | Sync color picker ↔ hex field, re-validate, re-render, schedule a save |
| Action buttons (`data-action`) | Dispatch to copy, download, export, import, reset or select-preview handlers |
| File input `change` | Validate and apply the imported settings |
| Logo image `error` (preview only) | Show a "logo could not be loaded" warning; the exported markup is unaffected |
| Preview mode radio | Toggle the light/dark preview background |

## Deliberate non-goals

- No Outlook API, Microsoft Graph, add-in or automatic installation. The user always pastes the signature themselves.
- No server, account system or database.
- No automatic sync: an installed signature changes only when the user pastes a new version.
