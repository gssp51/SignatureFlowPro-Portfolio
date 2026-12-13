# Narration Script: SignatureFlow Pro Demo

The demonstration video, **`SignatureFlowPro-Complete-Demo-Final.mp4`**, is narrated in the developer's own recorded voice. No synthetic voice or voice cloning was used. The narration has 13 sections and is laid over the captioned recording of the real application, `SignatureFlowPro-Demo.mp4` (2:16.8).

The section texts below are the planned wording. The recorded delivery is natural speech and may differ slightly. Sections 01 (introduction, which adds the developer's professional background) and 13 (closing thank-you) contain additional spoken content that is not transcribed here.

## Video structure

| | |
|---|---|
| Duration | 3:23.7 |
| Video | 1920×1080 (16:9), H.264, 30 fps |
| Audio | AAC, 48 kHz stereo, developer's own voice, no music |

| Time | Content |
|---|---|
| 0:00 – 0:17.9 | Opening title screen (SignatureFlow Pro; developer; technology), crossfading into the demo |
| 0:16.9 – 2:51.7 | The complete captioned application demo in its original order. Short still-frame holds at the end of some scenes give each narration section time to finish before the next caption. |
| 2:50.7 – 3:23.7 | Closing thank-you screen with the developer profile and other portfolio projects |

## Narration timeline

| # | Section | Final video time |
|---|---|---|
| 01 | Introduction | 0:00.8 – 0:31.9 |
| 02 | Live Preview | 0:33.5 – 0:40.1 |
| 03 | Technical Architecture | 0:41.2 – 0:51.7 |
| 04 | Validation and Security | 0:52.8 – 1:05.2 |
| 05 | Branding and Outlook-Compatible HTML | 1:06.3 – 1:25.9 |
| 06 | Social Media Links | 1:27.0 – 1:34.6 |
| 07 | Call-to-Action Buttons | 1:35.8 – 1:50.2 |
| 08 | Dark Preview | 1:51.3 – 1:58.3 |
| 09 | Rich HTML Clipboard | 2:00.8 – 2:10.8 |
| 10 | HTML Download | 2:11.9 – 2:22.4 |
| 11 | JSON Import and Export | 2:23.5 – 2:36.3 |
| 12 | Testing and Business Benefits | 2:37.5 – 2:50.9 |
| 13 | Closing | 2:52.2 – 3:20.7 |

Sections 02–12 each start 0.4 s after their scene's caption appears.

## Planned narration

**01. Introduction**
> Hi, I'm Gopal Shah. This is SignatureFlow Pro, an email signature generator I built from a business requirement. It lets staff update branded Outlook signatures without writing any code.

**02. Live Preview**
> As I edit the employee details, the live preview updates instantly.

**03. Technical Architecture**
> It runs fully in the browser, using HTML5, CSS3 and vanilla JavaScript. Hidden fields leave no gaps.

**04. Validation and Security**
> Input is checked as you type. Every value is safely escaped, so unsafe input never reaches the signature.

**05. Branding and Outlook-Compatible HTML**
> Colors, logo size and dividers are all configurable. Behind the scenes, one reusable engine builds the signature with tables and inline styles, because email clients like Outlook support only limited HTML.

**06. Social Media Links**
> Social links only appear when they're turned on and the web address is valid.

**07. Call-to-Action Buttons**
> These buttons are built as table cells with styled links, not HTML buttons. If an email client removes the styling, they still work as normal links.

**08. Dark Preview**
> The dark preview helps me check readability. Each email client still handles dark mode its own way.

**09. Rich HTML Clipboard**
> Copy for Outlook uses the Clipboard API to copy formatted HTML and plain text. Copy HTML Source gives the raw code.

**10. HTML Download**
> Download HTML creates a standalone file from the same template, so the preview, copy and download always match.

**11. JSON Import and Export**
> Settings are saved in the browser and can be exported as JSON. When I import a file, it's checked carefully before anything changes.

**12. Testing and Business Benefits**
> It's backed by forty automated tests and manual testing, including a real email sent and received in Apple Mail. The result is simple software that's easy to use and maintain.

**13. Closing**
> A personal closing and thank-you message (not transcribed).

## Skills covered

| Skill | Sections |
|---|---|
| Business requirement analysis | 01 |
| HTML5, CSS3 and vanilla JavaScript | 03 |
| Client-side software architecture | 03 |
| Reusable HTML signature generation | 05, 10 |
| Live preview | 02 |
| Outlook-compatible HTML design | 05, 07 |
| Rich HTML Clipboard API | 09 |
| Input validation and security | 04, 06 |
| JSON import and export | 11 |
| Automated and manual testing | 12 |
| Business benefits and maintainability | 01, 10, 12 |

## Audio editing

Only light editing was applied: silence at the start and end of each section was trimmed, low-frequency rumble was filtered, light noise reduction was applied where needed, and every section was matched to the same loudness. Speech speed, pitch and the natural pauses were not changed.

## Accuracy notes

- SignatureFlow Pro is presented as a portfolio solution built to address a real-world business requirement. It is not a completed or paid client engagement.
- "Forty automated tests" means 21 Node unit and validation tests and 19 browser functional tests, all passing. See [Testing-Summary.md](Testing-Summary.md).
- The Apple Mail result is a manual send-and-receive test performed by the developer. The narration makes no claim about Classic Outlook and does not claim that the signature works identically in every email client.
- All data shown in the video is fictional (ABC Logistics).
