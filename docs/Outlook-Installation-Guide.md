# Installing a SignatureFlow Pro Signature

This guide is for everyday users. You do not need to know HTML.

SignatureFlow Pro never changes Outlook or your email account automatically. You copy the signature yourself and paste it into your email program.

**Testing status**

| Client | Status |
|---|---|
| New Outlook for Windows | Primary target. The developer reports manual testing complete. |
| Apple Mail (macOS) | Installation, paste, and send/receive demonstrated |
| Classic Outlook for Windows | Deferred, not yet tested. Steps are provided for reference. |
| Outlook on the web, Gmail | Steps provided; not individually documented |

Menu names can differ slightly between versions.

---

## 1. New Outlook for Windows (primary)

1. Open SignatureFlow Pro in Chrome or Edge, then enter the employee and company details.
2. Customize the branding, social links and buttons. Check the **Live preview**.
3. Click **Copy Signature for Outlook** and wait for the green confirmation message.
4. In New Outlook, click the **Settings** gear (top right), then go to **Accounts** > **Signatures**.
5. Select the correct email account, then click **+ New signature**.
6. Type a name (for example, *Work signature*), click inside the editor, press **Ctrl+V**, then click **Save**.
7. Optional: under **Select default signatures**, choose this signature for new messages and/or replies and forwards, then click **Save**.
8. Create a new email (insert the signature from the **Signature** menu if needed) and send a test message to yourself.
9. In the received email, check the layout, the logo, and that the phone, email, website, social and button links all work.

### Updating an existing signature

1. Open SignatureFlow Pro. Your last settings load automatically, or use **Import Settings** to load a saved file.
2. Make your changes and click **Copy Signature for Outlook**.
3. In New Outlook, go to **Settings** > **Accounts** > **Signatures** and select the existing signature.
4. Click inside the editor, press **Ctrl+A**, then **Ctrl+V** to replace the old content.
5. Click **Save** and send yourself a test email.

Changes in SignatureFlow Pro do **not** sync to Outlook automatically. Repeat these steps whenever the signature changes.

### Manual copy fallback

If the copy button reports a problem, or Outlook pastes plain text:

1. In SignatureFlow Pro, click **Select signature in preview**, or drag your mouse across the whole preview signature.
2. Press **Ctrl+C**, then paste into the Outlook signature editor with **Ctrl+V**.

Opening the generator from a local `localhost` web server can also help if the browser restricts clipboard access for local files.

---

## 2. Classic Outlook for Windows (deferred, not yet tested)

1. Click **Copy Signature for Outlook**.
2. In Classic Outlook, go to **File** > **Options** > **Mail** > **Signatures…**
3. Click **New**, enter a name and click **OK**.
4. Click inside **Edit signature** and press **Ctrl+V**.
5. Under *Choose default signature*, select the account and the signature for new messages and/or replies.
6. Click **OK** and send yourself a test email.

What to expect: Classic Outlook displays email with Microsoft Word. Rounded button corners appear square and spacing may differ slightly, but buttons keep their colors and remain clickable. The buttons use cell background colors and padding to support this.

---

## 3. Outlook on the web

1. Copy the signature in SignatureFlow Pro.
2. Go to **Settings** (gear) > **Account** > **Signatures** (in some versions, **Mail** > **Compose and reply**).
3. Create a new signature, click inside the editor and press **Ctrl+V**.
4. Choose the defaults, click **Save** and send a test email.

## 4. Gmail (web)

1. Copy the signature in SignatureFlow Pro.
2. Go to **Settings** (gear) > **See all settings** > **General** > **Signature**.
3. Click **Create new**, name the signature, click inside the box and press **Ctrl+V**.
4. Choose the defaults, then click **Save Changes** at the bottom of the page.

## 5. Apple Mail (macOS)

1. Copy the signature in SignatureFlow Pro.
2. In Apple Mail, go to **Mail** > **Settings** > **Signatures**.
3. Select the account, click **+** and name the signature.
4. **Uncheck** *Always match my default message font*, then paste into the right-hand box with **Cmd+V**.
5. Close the window and send yourself a test email.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| The logo does not appear | The logo must be a public **https://** image address; local files cannot be used. Some email programs block images until the reader allows them. |
| Pasted text has no formatting | Use the manual copy fallback above. |
| A link does not work | Check the address in SignatureFlow Pro. Links must start with `https://` or `http://`. |
| The copy button shows an error | Fix the highlighted fields first. Copying is blocked while a field has an error. |
| Colors look different in dark mode | Email programs adjust colors in dark mode in their own way. Check readability in a test email. |
