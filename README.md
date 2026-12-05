# Medidoc Bridge

A patient-controlled health records prototype that lets a new doctor see a patient's past reports and medicines, without the patient carrying paper files, and without the records being open to tampering.

Built for INNOVATE INDIA – Hackathon 2026 (DevHarbour on Unstop), Healthcare and Medical Tech track.

**Live prototype:** https://medidocbridge.netlify.app

> This is a prototype. All names, hospitals, reports and numbers are dummy data. Nothing is sent to a server.

## The problem
When a patient changes doctor or hospital, the new doctor often starts without the earlier reports and medicines. Paper reports get lost or altered, and patients cannot easily prove a report is genuine.

## What it does
- **Hospital:** signs up, logs in, enters the patient ID, and the patient approves the request. Then the hospital adds the report, with medicines, treating doctor and contact details, and seals it.
- **Patient:** creates an account, sees their reports with search and filters, and approves or rejects access requests by tapping the matching code (like a new-device sign-in approval).
- **Doctor:** requests access with the patient ID, and after approval sees the original reports and a one-page summary (key points, medicines history, out-of-range results, timeline).
- **Tamper check:** every sealed report gets a SHA-256 fingerprint. The doctor can compare the sealed fingerprint with the current one and see Match or Modified. A demo button simulates tampering.
- **Emergency card:** when the patient cannot approve, a doctor fills a reason form and sees a limited card (blood group, allergies, emergency contact, basic details, no reports). The patient is notified.
- **Opening animation:** a short logo intro plays when the app opens, with a Skip button.
- **Languages:** English, Hindi, Telugu, Tamil, Malayalam and Kannada, including names, medicines, units and blood groups.
- **Settings:** five themes (Automatic, Light, Dark, Warm, High contrast) and a Help screen that explains every option.

## Try it
1. Open the live link on a phone or at phone width.
2. Hospital tab: use the demo hospital, enter patient ID `SC-1001`, then approve on the Patient tab by tapping the matching code.
3. Fill in a report and seal it.
4. Doctor tab: request access to `SC-1001`, open the summary and an original report, then try the fingerprint check and the tamper demo.
5. Change the language and theme from the menu at the top right.

## Tech stack
- HTML, CSS and vanilla JavaScript in a single file (`index.html`), no framework and no build step
- Mobile-first responsive layout
- Web Crypto API (SHA-256) for report fingerprints
- Browser `localStorage` for demo accounts
- Intl APIs for dates and language-aware text

## Not in the prototype (full product)
Real SMS and email delivery, OTP fallback, AI reading of report photos, national ID matching, and emergency-access opt-in and audit logging. These are described in the app's Help screen under "In the full product".

## Run locally
Open `index.html` in any modern browser.

## Author
G Chaitanya Sai
