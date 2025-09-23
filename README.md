# TGAOEM - Smart Image Analyzer

This application, developed by Mohammed Naji Al-Hanaki (Saeid AL-Yhudi), allows users to analyze images. It features image upload, URL input, camera capture, image cropping, and detailed analysis using the Gemini API. The application supports multiple languages (Arabic, English, and French).

## Pre-Launch Checklist

Before deploying your application to a live production environment, it is **critical** to complete the following steps to ensure functionality, security, and compliance.

1.  **✅ Set Production Environment Variables**:
    *   In your hosting provider (e.g., Firebase), ensure you have set all the required environment variables listed in `.env.example`. This includes your final `API_KEY`, all `FIREBASE_*` keys, and your `ADSENSE_*` IDs. **Your app will not function without these.**

2.  **✅ Update SEO & AdSense Files**:
    *   **`/public/sitemap.xml`**: Open this file and replace the placeholder URL (`https://corded-palisade-456909-r9.firebaseapp.com/`) with your final production domain.
    *   **`/public/sellers.json`**: Update the `sellerId` to match your AdSense Publisher ID and the `domain` to your final URL.
    *   **`/public/app-ads.txt`**: Update the publisher ID to match your own.

3.  **✅ Update PWA & App Link Configuration**:
    *   **`/public/.well-known/assetlinks.json`**: If you have a corresponding Android app, update the `package_name` and `sha256_cert_fingerprints` to match your app's details from the Google Play Console.
    *   **`/public/manifest.json`**: Review the `name`, `short_name`, and `description`. If you have an IARC rating ID, replace the placeholder.

4.  **✅ Generate All Required Image Assets**:
    *   The PWA manifest (`manifest.json`) references numerous icons and screenshots. **You must create these `.png` files** and place them in the correct directories:
        *   **/public/icons/**: Create all `app-icon-*.png` and `app-maskable-icon-*.png` files. Failure to do so will result in a non-compliant PWA and broken icons.
        *   **/public/screenshots/**: Create the referenced `screenshot-*.png` files for a better installation experience on supported platforms.

5.  **✅ Review Legal Documents**:
    *   Review the content in `/public/privacy_policy.html` and `/public/terms_of_service.html` to ensure they accurately reflect your data handling practices and terms.

6.  **✅ Final Testing**:
    *   Run a final build using `npm run build`.
    *   Test the application thoroughly on multiple devices (desktop, mobile) and browsers (Chrome, Firefox, Safari).
    *   Test all core functionalities: image upload, URL analysis, camera capture, user login (if configured), and analysis history.

---

## Features

- Image input via file upload, direct URL, or camera capture.
- Image cropping and editing capabilities using Cropper.js.
- Detailed image analysis using Google's Gemini API:
  - Primary description of the image.
  - Comprehensive information (general summary, uses, benefits, harms, medication details if applicable, origin, materials, cultural significance, etc.).
  - Grounding sources from Google Search.
  - Suggested search links for e-commerce and other platforms.
  - Keyword tag extraction for quick topic exploration.
  - Interactive chat ("Ask Gemini about this image") with suggested follow-up questions.
  - Customizable analysis persona and response temperature.
- Multi-language support (English, Arabic, French).
- Progressive Web App (PWA) features for an installable, app-like experience:
  - Installable to home screen.
  - Offline support for basic app shell and cached assets via Service Worker.
  - Share Target functionality: Receive images shared from other apps.
  - Push Notifications, Background Sync, and Periodic Background Sync for enhanced engagement and reliability.
  - App-like look and feel with `display: standalone`.
- Responsive design for various screen sizes.
- Image analysis history (stored locally for guests, in the cloud for logged-in users).
- AdSense integration with `app-ads.txt` for ad inventory verification.
- Sitemap (`sitemap.xml`) for SEO.

---

## Setup and Deployment

This guide outlines the steps for local development and deploying the application to Firebase.

### 1. Local Development Setup

1.  **Install Dependencies**: Run `npm install` in your terminal.
2.  **Create Environment File**: Copy the `.env.example` file to a new file named `.env`.
3.  **Add API Keys**: Open the new `.env` file and fill in all the required API keys and configuration values as described in the file.
4.  **Run the App**: Run `npm run dev` to start the local development server.

---

### 2. Deployment to Firebase

This project can be deployed using the Firebase Console UI (recommended for the new App Hosting product) or via the Firebase CLI.

#### **A. Deployment via Firebase Console (App Hosting)**

This is the recommended path if you are using Firebase's newer App Hosting service, which simplifies connecting to a backend.

1.  Go to your Firebase project in the console.
2.  Navigate to the "Hosting" section and choose "App Hosting".
3.  Follow the setup wizard.
4.  **Configure Backend**: When you see the step "Configure your backend", you'll be asked to "Create an ID for your backend". This is a unique name for your backend service within Firebase.
    *   A good, conventional ID would be `tgaoemai-backend`.
    *   Enter this ID and continue the setup.
5.  **Connect GitHub Repository**: You will likely be asked to connect your GitHub repository to enable automatic builds and deployments on every push.
6.  **Environment Variables**: During the setup, you will be prompted to add your secrets/environment variables (like `API_KEY`, `FIREBASE_API_KEY`, etc.). Add all the variables from your `.env` file here. Firebase will securely store them and make them available during the build process.

#### **B. Deployment via Firebase CLI (Traditional Hosting & Functions)**

This method uses the command line and is suitable for deploying to the classic Firebase Hosting and Cloud Functions services.

1.  **Initial Setup (One-Time)**:
    *   Install the Firebase CLI: `npm install -g firebase-tools`
    *   Log in: `firebase login`
    *   Configure Project: Open `.firebaserc` and set your Firebase Project ID.

2.  **Set Environment Variables for Cloud Functions**:
    *   For any secrets your Cloud Functions need, set them using the CLI. For example:
    ```bash
    firebase functions:secrets:set API_KEY
    # When prompted, paste your secret key.
    ```
    *   **Note**: The frontend keys (like `FIREBASE_API_KEY`) are handled by the build process and should be set in your CI/CD provider's environment variables, not in Cloud Functions config.

3.  **Deploy**:
    ```bash
    firebase deploy
    ```
    *   This command will build your Vite app and deploy the static files to Hosting and your functions to Cloud Functions.

---

## Project Structure

-   `vite.config.ts`: Configures the build process.
-   `index.html`: Main HTML file entry point.
-   `index.tsx`: Main React entry point.
-   `App.tsx`: Root React component.
-   `components/`: Contains all reusable React components.
-   `services/`: Modules for interacting with external services (Gemini, Firebase, etc.).
-   `public/`: **Contains all static assets.** Files in this directory are served from the root of your website (e.g., `public/robots.txt` becomes `your-site.com/robots.txt`).
    -   `public/service-worker.js`: Handles caching and PWA features.
-   `dist/`: This directory is created by `npm run build` and contains the final, optimized files for deployment.
-   `functions/`: Source code for Firebase Cloud Functions.
