# SMART Dialysis Patient Summary

A patient-facing SMART on FHIR app for dialysis patients. It helps a patient review and share available treatment information when traveling or when a natural disaster closes their dialysis clinic. The main feature creates an encrypted International Patient Summary (IPS) and a QR code that a care team can scan.

The app runs as static HTML, CSS, and JavaScript on GitHub Pages and connects to the SMART Health IT R4 sandbox, which contains synthetic patients only.

## What changed from the starter app

The app keeps the patient-facing SMART sign-in flow and adds a dialysis-focused summary: dialysis date, dry weight, pre/post treatment blood pressures, and hepatitis B surface antigen result/date. It also supplies labeled local synthetic examples when the selected record lacks them and includes a readable dialysis section in the QR-linked IPS. It remains read-only against the patient’s FHIR record.

## Recording requirements

The recording should show and explain all five required items. The sixth item is optional.

| # | Requirement | What to show and explain |
| --- | --- | --- |
| 1 | **Working app and clear purpose** | Show the app working, identify dialysis patients as the intended users, explain travel and clinic-closure continuity, demonstrate the QR health-link feature, and describe the dialysis-focused additions compared with the starter app. |
| 2 | **FHIR data retrieval and use** | Show the patient, allergy, medication, and observation information retrieved. Explain the FHIR resources and patient-scoped requests, and how they populate the patient summary and IPS. |
| 3 | **SMART workflow and settings** | Show the patient standalone launch, requested read-only scopes, authorization, return to `index.html`, and how the SMART client uses the access token for FHIR requests. |
| 4 | **Accurate and understandable information** | Explain the patient-friendly labels, the dialysis date, pre/post blood pressures, dry weight, and hepatitis B surface antigen result/date. Show how missing fields are labeled and explain that no returned data does not prove the patient has no such information. |
| 5 | **Responsible development** | Explain that the sandbox patients and local dialysis examples are synthetic, that FHIR access is read-only, how client secrets and tokens are handled, and the limitations of the public demo services. |
| 6 (optional) | **Kill the clipboard** | Show the QR code and explain how a patient can share available dialysis-related medication orders, blood-pressure readings, hepatitis B surface antigen dates, and other summary information while traveling or during a clinic closure, reducing repeated data entry and reliance on a stack of papers. |

## Try the app

- **Patient sign-in:** [launch the app](https://katferrell.github.io/DialysisApp/launch.html)
- **App home:** [My summary](https://katferrell.github.io/DialysisApp/)
- **Hosting check:** [health.html](https://katferrell.github.io/DialysisApp/health.html)

1. Open the patient sign-in page.
2. Choose a synthetic patient in the SMART sandbox and approve the requested read permissions.
3. The browser returns to **My summary**.
4. Select **Create health link** to create an encrypted summary and QR code.

## FHIR data and SMART workflow

The app uses SMART patient standalone launch. `launch.html` calls `FHIR.oauth2.authorize()`; after authorization, `index.html` calls `FHIR.oauth2.ready()` to obtain the authorized client and selected patient context.

The launch requests these read-only scopes:

```text
launch/patient openid fhirUser
patient/Patient.read
patient/AllergyIntolerance.read
patient/MedicationRequest.read
patient/Observation.read
```

The app reads:

- **Patient** for identity and demographics.
- **AllergyIntolerance** for allergy records.
- **MedicationRequest** for medication orders.
- **Observation** for results and dialysis-related measurements.

Requests are scoped to the selected patient. The app assembles an IPS in the browser because the sandbox does not provide `Patient/$summary`. FHIR patient resources are read only; the app does not create, update, or delete them.

When the selected record does not contain the dialysis examples, the app adds clearly labeled synthetic examples in browser memory. They are included in the displayed summary and health link, but are not sent to or saved on the FHIR server. Example values include pre-dialysis blood pressure 142/88 mmHg, post-dialysis blood pressure 124/76 mmHg, dry weight 70 kg, and a non-reactive hepatitis B surface antigen result dated 10 days before launch.

## Information and limitations

The page shows patient identity, allergies, medications, observations, and a dialysis summary with the latest available dialysis date, pre/post blood pressures, dry weight, and hepatitis B surface antigen result/date. Repeated medication entries with the same name and dosing instructions are shown once; different dosing instructions remain separate.

Fields with no matching result display **Not recorded**. Empty lists mean no matching resources were returned by the sandbox, not that the patient has no allergies or medications. The app shows what the sandbox returns; it does not verify the clinical accuracy or completeness of that data. The synthetic examples are for demonstration and must not be treated as clinical measurements.

## Health links and privacy

When the patient selects **Create health link**, the browser encrypts the IPS and uploads the encrypted file to the public [SHL demo API](https://api.vaxx.link). The QR code opens the [SMART Health Link viewer](https://viewer.tcpdev.org/). The decryption key is carried in the link fragment. The demo API and viewer are for testing; a real deployment should use controlled services and suitable retention settings.

The repository contains no client secret. The app is a public client, and the SMART access token is managed by `fhirclient.js` in the browser session. Use only synthetic sandbox data, never real patient information.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Loads and displays the patient summary and creates the IPS health link. |
| `launch.html` | Starts the patient standalone SMART launch. |
| `launch/launch.html` | Optional patient-selection page for the synthetic sandbox. |
| `health.html` | Confirms that GitHub Pages is serving the site. |
| `.nojekyll` | Tells GitHub Pages to serve the static files as-is. |

## GitHub Pages setup

1. Open **Settings → Pages → Build and deployment**.
2. Select **Deploy from a branch**, then choose **main** and **/(root)**.
3. Save and wait for GitHub Pages to publish the site.

The URLs above use the default project-site address for this repository. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/` instead.
