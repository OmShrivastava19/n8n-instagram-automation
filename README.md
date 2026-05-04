# 🚀 n8n Instagram Automation

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![n8n](https://img.shields.io/badge/workflow-n8n-orange)](https://n8n.io)

Automate Instagram content creation using AI + no-code workflows. This project generates science facts, creates images, designs posts, and publishes them automatically to an Instagram Business account via the Meta Graph API.

## ✨ Features

- **AI Content:** Google Gemini for copy and captions
- **AI Images:** Pollinations for image generation
- **Design Rendering:** HTML → Image via HTCI for post templates
- **Publishing:** Upload & publish via Meta Graph API
- **Optimized Posts:** 4:5 (1080×1350) output

## Quick Start

- **1. Import the workflow:** Open n8n and import [workflow/instagram-automation.json](workflow/instagram-automation.json)
- **2. Add credentials:** Configure Google Gemini and HTCI credentials in n8n (HTCI uses HTTP Basic Auth)
- **3. Create `.env` file** in the workflow host with the variables below
- **4. Connect Instagram:** Ensure the Instagram account is a Business account linked to a Facebook Page
- **5. Activate workflow:** Enable the workflow in n8n to run on schedule

Example `.env` (required):

```
META_TOKEN=your_long_lived_token
IG_USER_ID=your_instagram_user_id
```

Notes:

- Tokens typically expire (~60 days). Keep `META_TOKEN` refreshed.
- Images supplied to Meta must be publicly accessible URLs.

## Configuration Details

- **HTCI (HTML to Image):** HTTP Basic Auth credential in n8n. Username = API ID, Password = API Key.
- **Gemini:** Add Google Gemini credential in n8n and grant necessary scopes for content generation.

## Files

- **Workflow:** [workflow/instagram-automation.json](workflow/instagram-automation.json)
- **Assets:** See the `assets/` folder for images and workflow diagram (`assets/workflow.png`).

## Troubleshooting

- **Auth errors:** Verify `META_TOKEN` is valid and `IG_USER_ID` matches the Business account.
- **Image upload fails:** Confirm image URL is reachable and served over HTTPS if required by Meta.
- **Workflow nodes failing:** Check node execution logs inside n8n for detailed error messages.

## Development & Contribution

- Contributions welcome — open an issue or PR with changes or feature requests.
- Suggested improvements: carousel support, hashtag optimization, multi-account posting, analytics.

## License

This project is released under the MIT License. See [LICENSE](LICENSE) for details.

---
