# Firebase enquiries + admin dashboard

The contact section's **Hire me** button opens a project enquiry form. It writes to the `projectRequests` Firestore collection. The private dashboard is `admin.html` and is restricted to the verified Google account `singhagrim36@gmail.com` in both the UI and Firestore rules. The shared client Firebase configuration is in `firebase-config.js`; Firebase web config is public by design. Never add a service-account private key to this static site.

## One-time setup in Firebase Console

1. Open project **portfolio-agrimsingh**.
2. Create/enable **Cloud Firestore** (production mode is fine before publishing the rules below).
3. In **Authentication → Sign-in method**, enable **Google** and select the project support email.
4. In **Authentication → Settings → Authorized domains**, add the deployed Vercel domain (and any custom domain). The Firebase auth domain is already in the app config.
5. Publish the rules in `firestore.rules`. From this folder, with Firebase CLI installed and authenticated, run:
   ```sh
   firebase deploy --only firestore:rules
   ```
   Or paste the rules into Firestore → Rules and publish there.
6. Deploy the contents of this folder to Vercel as a static site. The home page is `index.html`; the About page is `about.html`; admin dashboard is `admin.html`.
7. Test a submission on the deployed URL, then open `/admin.html` and sign in with **singhagrim36@gmail.com**. The dashboard supports reviewing the last 100 enquiries and changing status (New, Reviewing, Replied, Closed).

## Important security note

Firestore rules restrict enquiry reads/updates to Agrim's verified Google email and constrain anonymous submissions to the fields and sizes expected by the form. A public client-side form can still receive spam or incur Firestore usage from automated callers; Firestore rules alone do not rate-limit submissions. Before sharing the link widely, enable **Firebase App Check** for the web app (reCAPTCHA Enterprise or reCAPTCHA v3) and consider a server-side submission endpoint/Cloud Function for stronger abuse protection and rate limiting. The client also includes required-field validation and a hidden honeypot, but that is only a lightweight deterrent.

## Stored fields

`name`, `email`, `projectType`, `budget`, `timeline`, `contact`, `details`, `status` (starts as `new`), and `createdAt` (server timestamp). The form tells visitors their info is used to follow up about the enquiry.
