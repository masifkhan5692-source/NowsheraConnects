# Nowshera Connect 2.0

Starter source package for a local Nowshera marketplace Android app.

## What is included
- Android WebView app shell and responsive marketplace UI
- Cloudflare Worker API starter
- Cloudflare D1 database schema
- GitHub Actions workflow to build a debug APK automatically

## Important
This is a starter project, not a finished production marketplace. The database schema and API starter are included, but public launch requires deploying/configuring the Cloudflare Worker, setting secrets, testing authentication, and adding moderation/admin operations. Do not publish with demo credentials or placeholder API URL.

## GitHub upload
Upload the **contents of this folder** to the root of your GitHub repository. Do not upload only this README and do not upload the ZIP itself.

## Build APK
After uploading, open the repository's **Actions** tab. Run the workflow named **Build Android APK** (or push to the main branch). When it finishes, open the successful run and download the `nowshera-connect-debug-apk` artifact.

The workflow installs Gradle directly, so a Gradle wrapper is not required. The APK is a debug build for testing, not a Play Store release.

## Cloudflare setup (later step)
1. Create a Cloudflare D1 database.
2. Apply `cloudflare/schema.sql`.
3. Deploy `cloudflare/worker.js` as a Worker.
4. Set `JWT_SECRET` as a Worker secret.
5. Replace `API_BASE_URL` in `app/src/main/assets/www/app.js` with the deployed Worker URL.
6. Test registration and login before inviting users.
