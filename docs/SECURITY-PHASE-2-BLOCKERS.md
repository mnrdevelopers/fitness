# Security Upgrade — Phase 1 and Phase 2 Audit

## Scope and safety

This branch is based on `main` and intentionally does not modify production data, deployed Firebase configuration, Firestore data, or Firebase Console settings. The existing website UI and styles are retained; only the admin authentication gate's login method and copy were changed.

## Phase 1 — Admin authentication hardening

Implemented in this branch:

- Removed the hardcoded master-PIN authentication path from `assets/js/admin.js`.
- Removed the PIN form from `admin.html`; retained the existing Google sign-in control and layout.
- Admin dashboard visibility now follows Firebase Authentication's `onAuthStateChanged` state rather than a browser-controlled `sessionStorage` flag.
- Requires a verified Google identity whose normalized email matches the existing administrator allowlist.
- Unauthorized signed-in users are signed out and the dashboard remains hidden.
- Logout now calls Firebase Authentication `signOut()`.
- Legacy session flags are cleared on page load.

Important limitation: the email allowlist in JavaScript is only a user-interface gate. It is not a trusted authorization boundary. Firestore Security Rules (or a trusted backend using custom claims) must enforce admin permissions independently.

## Phase 2 — Firestore architecture audit

The client code currently accesses these collections:

| Collection | Observed client operations |
|---|---|
| `fit_leads` | Public lead create; dashboard list/read, status update, delete |
| `fit_programs` | Read/listen; admin create/update, seed, delete |
| `fit_recipes` | Read/listen; admin create/update, seed, delete |
| `fit_transformations` | Read/listen; admin create/update, seed, delete |
| `fit_products` | Read/listen; admin create/update, seed, delete |
| `fit_analytics` | Visitor summary increments |
| `fit_analytics_traffic` | Visitor event writes; dashboard reads |
| `fit_analytics_intent` | Program-interest writes; dashboard reads |
| `fit_analytics_products` | Product-click writes |
| `fit_users` | Signed-in user's profile write; dashboard user listing |

## Firestore rules supplied and proposed replacement

The user supplied the currently deployed Firestore rules, which allow every read and write to every document. This is a critical exposure: all Firestore documents can be read, overwritten, or deleted by anyone who can reach the project.

A proposed least-privilege ruleset has now been added as `firestore.rules` on this branch. It:
- Allows public reads of the four website catalog collections.
- Restricts catalog writes and lead reads/updates/deletes to a verified administrator email.
- Allows constrained public create-only writes for lead and analytics events.
- Restricts analytics event reads to the administrator.
- Allows a signed-in user to write only their own profile and requires the profile email to match the Firebase Auth email claim.
- Denies all unlisted documents by default.

The administrator email in this ruleset must be checked against the intended Firebase account before use. The browser allowlist is not relied on by the rules.

**Important remaining risk:** the current browser app updates the analytics summary document directly. The proposed rules constrain the summary counter updates but cannot provide robust abuse protection or trustworthy unique-visitor counting. A trusted server-side aggregation endpoint with App Check/rate limiting is recommended before production.

The current Cloud Storage rules were not provided, so Storage remains unaudited. No Firebase Console rules have been deployed or changed.

Before deployment, test the rules in the Firebase Emulator Suite against real sanitized document examples and all site flows. The proposed policy is a review candidate, not a verified production ruleset.


## Additional findings

- Firebase web configuration is embedded in browser files. A Firebase web API key is normally public application configuration, not an Admin SDK credential. Restrict it appropriately in Google Cloud and rely on Firebase Rules/App Check for protection.
- `fit_custom_firebase_config` is stored in browser localStorage and must never be treated as a secure secret store.
- The admin dashboard performs direct Firestore reads/writes. Browser-side checks alone cannot protect those operations.
- The repository does not include automated test/package configuration, so this branch has not been validated with a project test suite or Firebase Emulator.
- The existing admin UI has no server-side authorization boundary visible in this repository.

## Verification status

- Static source inspection: completed for the admin page, admin JavaScript, centralized Firestore client, login flow, public site script, tools script, messaging service worker, and Netlify headers.
- Hardcoded PIN references in the edited admin JavaScript: removed.
- Browser session authorization writes in the edited admin JavaScript: removed.
- UI redesign: none.
- Firestore rules deployment: not performed.
- Firebase Console settings or live data: not modified.
- Automated browser/Firestore emulator tests: not run.

This PR is deliberately a draft because Phase 2 cannot be safely completed until the actual deployed rules and document schema are reviewed.
