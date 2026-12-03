# PSACC Container Van Locator

A mobile-friendly yard operations app for tracking container vans by bay, block, stack, and position. It includes loading guide imports, yard movement and status updates, a Finder, History, backups, team roles, and an administrator-only shared-yard reset.

## New, empty workspace

This repository is a separate app at:

**https://ennanlaganva-app.github.io/psacc-van-locator/**

The app starts with no van or History records. It uses a **separate Firebase project** from the original Container Van Locator, so the old app’s data and Firebase usage are separate. The app does not import any backup or old records.

Firebase Authentication accounts and role assignments are also separate. Team members can use their existing email addresses, but each person must sign up in this new project and an Administrator must assign their role. Passwords and account IDs are not transferred from the original project.

## Roles

- **Operations Clerk:** Uploads loading guides and maintains consignee, vessel, voyage, and load type details.
- **Field Operator:** Reads manifest details, places and moves vans, and updates yard statuses.
- **Management:** Reads the shared manifest and yard details.
- **Administrator:** Uses all app functions, manages team roles, and can reset this app’s shared yard.

Roles come from this project’s `userRoles/{uid}` documents. Creating a Firebase account alone does not assign app access.

## Administrator reset

On Dashboard, an Administrator can choose **Reset shared yard** and type `RESET`. This clears van records, manifest details, and History in this app for all users. It keeps Firebase accounts and role assignments and does not affect the original app’s separate Firebase project. Offline copies for this app clear when the device reconnects. The action cannot be undone; download a backup first if records need to be kept.

## Firebase setup and rules

This app’s separate Firebase project has been created under `ennanlagan@gmail.com` with project ID `psacc-van-locator`. Its Web app is registered, Email/Password sign-in is enabled, and the empty Cloud Firestore database is in Singapore (`asia-southeast1`) on the Spark plan. Do not point this app at `psacc-van-locator-sync`. To recreate the setup, create a Cloud Firestore database in Native mode in the new project and add the Web app configuration to `firebase-sync.js`. This app’s yard data uses:

- `sharedYardRecordsV3`
- `sharedYardManifestsV3`
- `sharedYardHistoryV3`
- `sharedYardControlV3`

Manifest details are stored separately from yard records and History. Rules restrict uploads and manifest writes to Operations Clerks and Administrators; Field Operators can change only yard locations and statuses; Management is read-only; only Administrators can advance the shared reset marker and physically remove older-generation documents. The new project is independent of the original project.

Before using the app, publish `firestore.rules` to the new project. The first Administrator must sign up in the new app, then the project owner must add a `userRoles/{uid}` document for that account with the string field `role: "administrator"`. After that one-time setup, use the app’s User management page to assign roles to teammates.

To publish the rules from this repository:

1. Sign in to the new Firebase project as a project owner or Firebase Rules editor.
2. Review `firestore.rules` and publish it in Firebase Console → Firestore → Rules, or link this folder to the new project with the Firebase CLI and run `firebase deploy --only firestore:rules`.

The site deployment workflow does not publish Firestore rules. Rules are deployed separately.

## GitHub Pages deployment

The repository uses GitHub Pages and has no build tool. The workflow copies only the site files into its Pages artifact. It stamps a short commit ID into the service worker cache name and Firebase module URL before deploying. This prevents installed copies from reusing an older cached app shell.

For GitHub Pages on the free plan, keep this repository public and enable Pages with the GitHub Actions source. The expected site address is the URL above. Add `ennanlaganva-app.github.io` to the new Firebase project under Authentication → Settings → Authorized domains.

## Local use

Open `index.html` through a local web server for module and service-worker support. Signed-in users can keep an offline copy in this browser; when connected, it syncs with this app’s V3 workspace. Browser storage keys are separate from the original app’s keys.
