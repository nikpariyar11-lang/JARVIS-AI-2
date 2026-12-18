# JARVIS AI Android Starter v1.2 — Free-tier build

This project is designed to start at $0 using the Gemini API free tier and Render free web service. Free-tier availability and quotas depend on the Google account, model, region and current policy; no unlimited usage or uptime is promised.

## Cloud setup (no billing account)

1. Create/sign in to Google AI Studio: https://aistudio.google.com/ .
2. Create a Gemini API key under Get API key. Keep the project on the Free tier; do not attach a paid billing account.
3. Create a long random `JARVIS_ACCESS_TOKEN` (32+ random bytes). Keep it private.
4. Push this project to a private GitHub repository.
5. In Render, create a Blueprint from that repository. Upload the contents of the `JarvisAI-Android` project folder to the root of a private GitHub repository. The Blueprint file will then be `backend/render.yaml`.
6. Set `GEMINI_API_KEY` and `JARVIS_ACCESS_TOKEN` in Render's Environment settings. Keep `GEMINI_MODEL` set to a model marked free for your account in AI Studio. The default `gemini-2.5-flash` may need changing if Google changes availability.
7. Deploy. Wait for `/health` to report healthy. Copy the HTTPS service URL.
8. In the Android app Settings, enter the Render HTTPS base URL and the same access token.

Render free web services sleep after 15 minutes idle, can take about a minute to wake, and have ephemeral local files. JARVIS stores chat and memories locally on the phone, not on Render. Do not use Render's local disk for user data.

## Android build

Open `JarvisAI-Android` in Android Studio, use JDK 17, sync Gradle, connect an Android phone with USB debugging or use an emulator, and press Run.

## Current features

- Compose chat interface
- Local Room chat history and editable memories
- Authenticated HTTPS backend
- Gemini text generation through the backend
- Offline fallback showing local memories

## Not yet implemented

Full offline model inference, document import/indexing, live web search tools, speech, background actions, phone automation and multi-step verified execution. These are subsequent modules.

## Privacy and safety

Google's free-tier service may use submitted content to improve its products and may be subject to human review under its terms. Do not send confidential government/office records, personal identifiers, bank details, passwords or sensitive documents through the free-tier cloud model. Keep sensitive knowledge local. Review current Google terms and free-tier limits before use. Keep both API key and backend token out of source code and APKs. Never commit secrets to GitHub.

## Build an installable APK for free (GitHub Actions)

This project includes `.github/workflows/android-debug-apk.yml`.

1. Create a **private** GitHub repository.
2. Upload the contents of this `JarvisAI-Android` folder to the repository root (the `.github` folder must also be uploaded).
3. Open the repository's **Actions** tab and select **Build JARVIS Android APK**.
4. Click **Run workflow** if it has not started automatically.
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run. Under **Artifacts**, download `jarvis-debug-apk`.
7. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
8. Transfer `app-debug.apk` to your Android phone and tap it to install. Android may ask you to allow installation from that file manager/browser. Only enable this for the app you used to download the APK, then turn it off again after installation.

This is an unsigned debug APK for personal testing, not a Play Store release. GitHub Actions provides a free monthly allowance for eligible public/private repositories, subject to account limits. Do not put Gemini API keys or backend access tokens in GitHub source files.
