# D2L WhoAmI Widget (Local Token)

A drop-in Brightspace **widget** that displays the signed-in user's **name, pronouns, username, user ID,** and **profile image**.  
No external auth helpers — it uses your **local CSRF token** (`X-Csrf-Token`) and same-origin requests.

> **Why this exists:** Simple, reliable identity display for course homepages and dashboards, following production-safe patterns (no template literals that trigger the `$6605` bug, inline CSS only).

## Features
- Calls **`/d2l/api/lp/1.43/users/whoami`** for identity details
- Calls **`/d2l/api/lp/1.43/profile/myProfile`** and **`/d2l/api/lp/1.43/profile/myProfile/image`** for profile and image
- Inline CSS only (widget-safe), no `<style>` tags
- **No template literals** in URLs to avoid the `$6605` orgUnitId rewrite bug
- Fallback **initials avatar** if no profile image is set
- Clear console logs for troubleshooting

## Quick Start
1. Upload `whoami-widget.html` to your Brightspace **Files** area or the place you host your widgets.
2. Add a **Custom Widget** and paste the HTML contents.
3. Save and place the widget on a homepage.

> This widget assumes the browser has a valid `X-Csrf-Token` in **localStorage** and that you're authenticated to the same Brightspace domain.

## Required Endpoints
- `GET /d2l/api/lp/1.43/users/whoami`
- `GET /d2l/api/lp/1.43/profile/myProfile`
- `GET /d2l/api/lp/1.43/profile/myProfile/image`

## Suggested Permissions (compare Prod vs Test)
- **Profile → Manage Own Profile** (needed for profile + image)
- **Account Settings → Set My Pronouns** (if you want pronouns populated)
- Optional if you extend fields:
  - **Users → View the Users’ Email Address**
  - **Users → View Users’ Org Defined IDs**

## Known Gotchas
- **`$6605` bug / template literal rewriting:** Never use template literals in widget URLs; always build strings via concatenation.
- **Cookies / SameSite:** Ensure Test and Prod share the same cookie policy so the local CSRF token is present and readable.
- **Tool enablement:** If the Profile tool is disabled for a role or in a test org, the image call can return empty.

## Troubleshooting
- Open DevTools → **Console**. You should see:
  - `🟡 Loading whoami...` → then the user object
  - `🟡 Loading profile (for image)…` → then image load logs
- If you get a `❌ Fetch error`, confirm role permissions, domain, and that `X-Csrf-Token` exists in localStorage.

## Preview
Add a screenshot named `preview.png` to the repo root. The README will pick it up automatically.

![Widget preview](./preview.png)

## License
MIT — see `LICENSE` (or replace with your organization’s license policy).
