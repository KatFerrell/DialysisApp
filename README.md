# SMART Dialysis Patient Summary

A patient-facing SMART on FHIR app for dialysis patients. It helps a patient review and share available treatment information while traveling or when a natural disaster closes their dialysis clinic. Its main feature creates an encrypted International Patient Summary (IPS) and a QR code that a care team can scan.

The app runs as static HTML, CSS, and JavaScript on GitHub Pages and connects to the SMART Health IT R4 sandbox, which contains synthetic patients only.

- **Patient sign-in:** [launch the app](https://katferrell.github.io/DialysisApp/launch.html)
- **Repository:** [KatFerrell/DialysisApp](https://github.com/KatFerrell/DialysisApp)

## Launch instructions

1. Open the patient sign-in URL above. It starts a patient standalone launch and redirects to the sandbox.
2. Choose a synthetic patient and approve the read permissions.
3. The sandbox returns to `index.html`, which shows **My summary** for the selected patient.
4. Select **Create health link** to build an encrypted summary and QR code.
5. Scan the QR code to open the SMART Health Link viewer.

If sign-in fails, close the tab and start again from the patient sign-in URL. After changing permissions, sign out and sign in again so the sandbox can issue a token with the current scopes.

## Requirement 1: Working app and clear purpose

**Who it is for:** dialysis patients who need to share treatment information with a care team.

**Purpose:** make available dialysis information easier to provide during travel or when a natural disaster closes a dialysis clinic, so patients have a scannable summary instead of relying on a stack of papers or entering the same details repeatedly.

**What the app does:** after patient sign-in, it shows demographics, allergies, medications, observations, and a dialysis-focused summary. The patient can create an encrypted IPS health link and QR code for sharing.

**What changed from the starter app:** the patient-facing SMART sign-in flow remains. The app adds dialysis date, pre/post-treatment blood pressure, dry weight, and hepatitis B surface antigen result/date; local synthetic examples for demonstrations; and a readable dialysis section in the QR-linked IPS.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 at `https://launch.smarthealthit.org/v/r4/sim/…/fhir`. It provides synthetic patient data.

| Resource | Request | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` | Patient name, birth date, gender, and marital status |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=20` | Allergy list |
| MedicationRequest | `MedicationRequest?patient={id}&_count=20` | Medication list |
| Observation | `Observation?patient={id}&_count=100` with pagination | Results and dialysis summary |

The patient ID comes from the authorized SMART client. Each search is filtered to that selected patient. The app uses LOINC-coded Observations for dialysis date (`72049-0`), blood pressure (`85354-9`), dry weight (`8341-0`), and hepatitis B surface antigen (`5196-1`). Blood pressure panels carry systolic and diastolic components.

The app builds an IPS document in the browser because the sandbox does not provide `Patient/$summary`. The same resources populate the visible summary and the encrypted health link. If the selected record lacks demonstration examples, the app adds clearly labeled synthetic examples in browser memory only. They are not sent to or saved on the FHIR server.

## Requirement 3: SMART workflow and settings

The app uses [fhirclient.js 3.0.1](https://docs.smarthealthit.org/client-js/) from jsDelivr.

| Setting | Value |
| --- | --- |
| Launch | Patient standalone SMART launch |
| Client ID | `my_web_app` (public client; no client secret) |
| Redirect URI | `index.html` |
| FHIR server | SMART Health IT R4 sandbox `iss` built in `launch.html` |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/Observation.read` |
| Access | Read-only FHIR access for the selected patient |

`launch.html` calls `FHIR.oauth2.authorize()` with the client ID, scopes, redirect URI, and sandbox issuer. The sandbox prompts the user to select a synthetic patient and approve access. It redirects to `index.html` with the authorization response. `index.html` calls `FHIR.oauth2.ready()` to complete authorization and get the SMART client. The app then calls `client.patient.read()` and `client.request()`; the library attaches the resulting access token to FHIR requests.

The app does not request Observation write access and does not create, update, or delete patient resources.

## Requirement 4: Accurate and understandable information

- Labels use familiar patient-facing wording, including **Pre-dialysis blood pressure**, **Post-dialysis blood pressure**, **Dry weight**, and **Hepatitis B surface antigen**.
- Dialysis and lab dates are shown with their results when available. Blood pressure values include systolic and diastolic numbers with units.
- Missing individual values display **Not recorded**. Empty lists say **None recorded**, meaning the sandbox returned no matching entries; this does not establish that the patient has none.
- Medication rows with the same name and dosing instructions are shown once. Entries with different dosing instructions remain separate.
- The app presents the data returned by the sandbox; it does not verify that the record is complete or clinically accurate.
- Synthetic dialysis examples are visibly identified as demonstration data. Example values include 142/88 mmHg before treatment, 124/76 mmHg after treatment, dry weight 70 kg, and a non-reactive HBsAg result dated 10 days before launch. These examples are not clinical measurements.

## Requirement 5: Responsible development

- **Synthetic data only:** use the SMART Health IT sandbox, not real patient data.
- **Read-only access:** FHIR scopes grant patient-scoped read access only.
- **Secret protection:** the repository contains no password, access token, or client secret. The app is a public client. `fhirclient.js` manages the access token in the browser session; **Sign out** clears the session storage.
- **Health-link handling:** the browser encrypts the IPS and uploads the encrypted file to the public [SHL demo API](https://api.vaxx.link). The link fragment contains the decryption key and is not sent in ordinary HTTP requests. The QR opens the [SMART Health Link viewer](https://viewer.tcpdev.org/).
- **Limitations:** the sandbox may have incomplete records; synthetic examples are only for demonstration; the public demo link service is not intended for production. A real deployment should use controlled hosting and suitable retention settings.

## Requirement 6 (optional): Patient-facing “Kill the Clipboard” feature

The QR health link lets a dialysis patient share available treatment information while traveling or when a natural disaster closes their clinic. The linked IPS can include medication requests, dialysis dates, pre/post-treatment blood pressures, dry weight, hepatitis B surface antigen result/date, and other information returned for the selected patient.

This can reduce the need to carry and repeatedly hand over a stack of papers or re-enter the same treatment details. The patient opens **Create health link**, then shares the generated QR code with the receiving care team.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Reads and displays the patient summary and creates the IPS health link. |
| `launch.html` | Starts patient standalone SMART sign-in. |
| `launch/launch.html` | Optional patient-selection page for the synthetic sandbox. |
| `health.html` | Confirms that GitHub Pages serves the site. |
| `.nojekyll` | Tells GitHub Pages to serve the static files as-is. |

## GitHub Pages setup

1. Open **Settings → Pages → Build and deployment**.
2. Select **Deploy from a branch**, then choose **main** and **/(root)**.
3. Save and wait for GitHub Pages to publish the site.

The URLs above use the default project-site address for this repository. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/` instead.
