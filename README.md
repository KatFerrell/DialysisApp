# SMART Dialysis Patient Summary

A patient-facing SMART on FHIR app for reviewing a selected synthetic patient in the SMART Health IT R4 sandbox. It displays patient demographics, allergies, medications, observations, and a dialysis summary. It runs as static HTML, CSS, and JavaScript on GitHub Pages.

## Target requirements

The following six items describe the requested project scope. The current app is a patient-facing summary; provider search, filters, patient result tables, and CSV/Power BI exports are not implemented yet.

1. **Provider launch:** Let HIM and quality-improvement staff launch the app through SMART on FHIR and work with synthetic sandbox patients.
2. **Combined patient filters:** Support up to eleven patient filters and combine selected filters with AND, including demographics, conditions, allergies, medications, and immunizations.
3. **Search results:** Show one row per matching patient with demographics, PID/MRN, and counts for conditions, allergies, medications, and immunizations.
4. **Patient record review:** Let staff open a patient record and review demographics, conditions, allergies, medications, immunizations, and recent observations.
5. **Export and share:** Export search results to CSV or a Power BI FHIR query, and let the user create an International Patient Summary for an individual record.
6. **Reduce the clipboard burden:** Give dialysis patients a QR code they can share instead of carrying a stack of papers. The linked summary should make available dialysis orders or medication information, pre- and post-treatment blood pressures, and hepatitis B surface antigen dates easy to review.

## Try the app

- **Patient sign-in:** [launch the app](https://katferrell.github.io/DialysisApp/launch.html)
- **App home:** [My summary](https://katferrell.github.io/DialysisApp/)
- **Hosting check:** [health.html](https://katferrell.github.io/DialysisApp/health.html)

1. Open the patient sign-in page.
2. Choose a synthetic patient in the SMART sandbox and approve the requested read permissions.
3. The browser returns to **My summary**, which shows the selected patient's record.
4. Select **Create health link** to prepare an encrypted summary and QR code for sharing.

If sign-in fails, close the tab and restart from the patient sign-in page. After changing permissions, sign out and sign in again so the sandbox can issue a token with the current scopes.

## What the app shows

- Patient name, date of birth, age, sex, and marital status.
- The latest dialysis date, pre- and post-dialysis blood pressure, dry weight, and hepatitis B surface antigen result.
- Allergy records, medication requests, and observation results.
- Repeated medication entries with the same name and dosing instructions are shown once. Entries with different dosing instructions remain separate.
- An encrypted International Patient Summary with a SMART Health Link and QR code.

The page adds clearly labeled synthetic dialysis examples in browser memory when they are missing from the selected record. They are not saved to the FHIR server. The example values include pre-dialysis blood pressure of 142/88 mmHg, post-dialysis blood pressure of 124/76 mmHg, dry weight of 70 kg, and a non-reactive hepatitis B surface antigen result dated 10 days before launch.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Loads the selected patient record, renders the summary, and builds the shareable health link. |
| `launch.html` | Starts the patient standalone SMART launch. |
| `launch/launch.html` | Optional patient selection page that starts a launch for the chosen synthetic patient. |
| `health.html` | Confirms that GitHub Pages is serving the site. |
| `.nojekyll` | Tells GitHub Pages to serve the static files as-is. |

## Data access

The app connects to the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/v/r4/sim/) and reads the patient selected during sign-in. It requests these patient-level scopes:

```text
launch/patient openid fhirUser
patient/Patient.read
patient/AllergyIntolerance.read
patient/MedicationRequest.read
patient/Observation.read
```

FHIR access is read-only: the app does not create, update, or delete patient resources. The synthetic dialysis examples are added only to the in-memory summary and the health link document.

The sandbox does not provide `Patient/$summary`, so the app assembles an International Patient Summary in the browser from the Patient, AllergyIntolerance, MedicationRequest, and Observation resources it reads. Empty or missing results mean that no matching data was returned by the sandbox; they do not establish that the patient has no such information.

## GitHub Pages setup

To publish the app from this repository:

1. Open **Settings → Pages → Build and deployment**.
2. Select **Deploy from a branch**, then choose **main** and **/(root)**.
3. Save and wait for GitHub Pages to publish the site.

The URLs above use the default project-site address for this repository. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/` instead.

## Health links and privacy

Creating a health link encrypts the summary in the browser, then uploads the encrypted file to the public [SHL demo API](https://api.vaxx.link). The QR code opens the [SMART Health Link viewer](https://viewer.tcpdev.org/). Treat the link as sensitive: its fragment contains the decryption key. The demo API is for testing; a real deployment should use a controlled host with its own retention and access settings.

The app is static and has no application server or client secret. Use it only with synthetic sandbox data, never real patient information.
