# Widget Details

This doc provides code-level notes and patterns specific to Brightspace widgets.

## Implementation Notes
- **No `auth.js`** or external helpers. All requests use `credentials: 'include'` and the **local CSRF token** from `localStorage`.
- **No `<style>` tags.** All styling is inline to respect widget rendering constraints.
- **No template literals.** Build URLs by string concatenation to avoid D2L's `$6605` rewrite issue in some contexts.
- **Verbose logging.** Look for emoji markers to follow the flow quickly in the browser console.

## Endpoints Used (LP 1.43)
- `GET /d2l/api/lp/1.43/users/whoami` — identity: FirstName, LastName, UniqueName, Identifier, Pronouns, ProfileIdentifier
- `GET /d2l/api/lp/1.43/profile/myProfile` — profile metadata
- `GET /d2l/api/lp/1.43/profile/myProfile/image` — image blob for the current user

## Minimal Permissions Checklist
- Profile → **Manage Own Profile**
- Account Settings → **Set My Pronouns** (optional but recommended)
- Users → **View the Users’ Email Address** (only if you add email display)
- Users → **View Users’ Org Defined IDs** (only if you add OrgDefinedId display)

## Extending the Widget
- Add an email line like: `UniqueName + "@delta.edu"` if permitted by policy.
- Add links to **Account Settings** or **Profile** for quick access.
- Add organization branding or theming via inline styles on the outer wrapper.

## Debug Tips
- Verify `localStorage.getItem('X-Csrf-Token')` is present while logged in.
- Ensure the domain/subdomain is exactly the same as your Brightspace environment to share cookies.
- If images fail, keep the **initials** fallback and check whether Profile Images are enabled for your org/role.
