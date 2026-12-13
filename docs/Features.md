# Features

SignatureFlow Pro lets non-technical users create and maintain professional HTML email signatures through a form, without editing HTML. All examples use fictional demo data.

## 1. Employee and company information

- Full name (required), job title, department and company name.
- Office phone, mobile phone, email, company website and office address.
- Phone numbers become `tel:` links, email becomes a `mailto:` link, and the website becomes an HTTPS link shown without the `https://` prefix (for example `www.example.com`).

**Business benefit:** staff details stay consistent across the company and can be updated in seconds.

## 2. Optional field visibility

- Each optional line has a **Show** switch.
- Hidden or empty fields are removed completely: no blank lines, no orphaned labels or separators.

**Business benefit:** one template serves roles that list different contact details, for example a mobile number for field staff only.

## 3. Company branding

- Logo image URL (public HTTPS), alternative text and logo width (40–240 px).
- Show/hide switches for the logo and the vertical divider line.
- Primary, secondary and text colors, using a color picker or hex input.
- **Text logo:** when no logo image is set, a branded text block is generated from the company name, for example *ABC / LOGISTICS*.
- **Broken-logo warning:** the preview warns when the logo URL cannot be loaded.

**Business benefit:** the signature matches the company's brand without design software, and it stays readable when images are blocked.

## 4. Social media links

- LinkedIn, Facebook, Instagram, X/Twitter and YouTube.
- Each has its own on/off switch and URL; only enabled links with a valid URL are shown.
- Rendered as text links, with no icon fonts, SVG or scripts, so they work in conservative email clients.

## 5. Call-to-action buttons

- Two independent buttons, with defaults *Request a Quote* and *Visit Our Website*.
- Each has an enable switch, text, destination URL, background color and text color.
- Built from table cells and styled links, so they remain readable and clickable if a client strips styling.

**Business benefit:** every email can drive traffic to a quote form, a campaign or the website.

## 6. Live preview

- The preview updates on every keystroke and setting change.
- It is shown on a white email-style background, with a **Light/Dark** background toggle for inspection.
- The preview, copy actions and download all use the same generated HTML.

## 7. Copy and export actions

| Action | Result |
|---|---|
| **Copy Signature for Outlook** | Formatted rich HTML plus plain text on the clipboard, ready to paste into a signature editor |
| **Copy HTML Source** | Raw HTML code, for developers or other signature tools |
| **Download HTML** | A standalone `signature-<name>.html` file |
| **View HTML source** | Read-only panel showing the generated code |

If the browser blocks clipboard access, the app explains why and selects the signature so the user can copy it manually with `Ctrl+C`. Success is never reported for a failed action.

## 8. Settings management

- **Auto-save:** settings are saved in the browser and restored the next time the app opens.
- **Export Settings:** downloads a versioned JSON backup.
- **Import Settings:** restores a backup after full validation. Invalid or incompatible files are rejected and current settings are kept.
- **Reset to Demo Data:** restores the fictional demo after confirmation.

**Business benefit:** settings for each employee can be saved, shared with an administrator and reused, so updates never start from scratch.

## 9. Validation and feedback

- Inline, field-level error messages, plus a summary banner.
- Invalid values are kept out of the signature until corrected.
- Copy, download and export are blocked while errors exist, and the app explains what to fix.
- Status messages for every action (success, information or error).

## 10. Installation guidance

- In-app steps for New Outlook for Windows.
- A full guide for New Outlook, Classic Outlook, Outlook on the web, Gmail and Apple Mail: [Outlook-Installation-Guide.md](Outlook-Installation-Guide.md).

## 11. Interface quality

- Professional header, consistent typography and a corporate color palette.
- Two-panel desktop layout (settings and preview) that stacks vertically on narrow screens.
- Accessible labels, focus styles, `aria-invalid` on invalid fields and a live region for status messages.

## Out of scope (by design)

- Automatic installation into Outlook or changes to email-client settings.
- Server-side storage, user accounts or multi-user administration.
- Image hosting (logos must already be publicly hosted).
