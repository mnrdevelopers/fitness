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

## Firestore rules intentionally not changed

No Firestore rules file or Firebase deployment configuration (`firebase.json`) was found in the repository tree. The currently deployed Firebase Console rules were not available through this repository audit.

It would be unsafe to author replacement rules from collection names alone. In particular, the app has public writes to leads and analytics, catalog seed/update flows, and per-user profile writes. The exact document schemas, existing rules, Storage rules, Firebase project environment, and intended public/private fields must be verified before producing enforceable rules. A guessed rules file could break legitimate site flows or expose data.

**Do not deploy guessed rules.** Before Phase 2 rules can be completed, provide/export:

1. Current Firestore Rules from Firebase Console (entire ruleset).
2. Current Cloud Storage Rules.
3. Representative sanitized documents (field names and value types only) for each collection above.
4. Confirmation whether public visitors should be allowed to read published programs, recipes, transformations, and products, and whether leads/analytics may be submitted without signing in.
5. Confirmation of the administrator account(s) that should have privileged access.

Then create a least-privilege ruleset, test it in the Firebase Emulator Suite against the observed app operations, and only then plan deployment.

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
