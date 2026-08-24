# Firebase + GitHub connection

This repository is configured for Firebase Hosting project `katch-crm`.

## Files in this repo

- `.firebaserc` selects Firebase project `katch-crm`.
- `firebase.json` configures Firebase Hosting to serve the `public` directory.
- `public/index.html` is a placeholder hosted page.
- `docs/workflows/` contains GitHub Actions workflow templates for Firebase Hosting deploys.

## Required GitHub secret

Add this repository secret in GitHub:

- `FIREBASE_SERVICE_ACCOUNT_KATCH_CRM`

The value must be the JSON content of a Firebase/GCP service account that can deploy Firebase Hosting.

## How to create the service account JSON

From Firebase Console:

1. Open project `katch-crm`.
2. Go to Project settings > Service accounts.
3. Generate a new private key.
4. Copy the full JSON file content into the GitHub repository secret named above.

From GitHub:

1. Open this GitHub repository.
2. Go to Settings > Secrets and variables > Actions.
3. Create repository secret `FIREBASE_SERVICE_ACCOUNT_KATCH_CRM`.

## Enabling automatic Firebase deploys

The workflow templates are stored in `docs/workflows/` because this Arena GitHub token does not currently have permission to push active workflow files into `.github/workflows`.

To enable deploys, copy these files into `.github/workflows/` in GitHub or from an authenticated local checkout with workflow permissions:

- `docs/workflows/firebase-hosting-pull-request.yml` -> `.github/workflows/firebase-hosting-pull-request.yml`
- `docs/workflows/firebase-hosting-main.yml` -> `.github/workflows/firebase-hosting-main.yml`

After that:

- Pull requests deploy Firebase Hosting preview channels.
- Pushes to `main` deploy to the live Firebase Hosting site.
