# Privacy Policy


## ⚠️ SUMMARY & MEDICAL NOTICE

MediGuard AI is designed with a local-first privacy model:

* **100% Local Profile Storage:** Profile details you enter (**Full Name**, **Email**, **Age**, and **Gender**) are stored locally on your device via `localStorage` and are not sent to a MediGuard AI backend server.
* **On-Demand Location Only:** Location access is requested only when you tap **Find Nearby Hospitals** and is used to launch mapping search results—never stored or tracked in the background by MediGuard AI.
* **Educational Reference Only:** Drug label information retrieved from public **U.S. FDA (openFDA)** sources is for informational and educational reference only and is **not** a substitute for professional medical advice, diagnosis, or treatment.

---

## 📋 Table of Contents

- [1. Information We Handle & Where It Lives](#1-information-we-handle--where-it-lives)
- [2. How Information Is Used](#2-how-information-is-used)
- [3. Location Permissions & External Maps](#3-location-permissions--external-maps)
- [4. External Data Sources & Third-Party Services](#4-external-data-sources--third-party-services)
- [5. Data Retention, Deletion & User Controls](#5-data-retention-deletion--user-controls)
- [6. Children's Privacy](#6-childrens-privacy)
- [7. Security & Limitations](#7-security--limitations)
- [8. Changes to This Privacy Policy](#8-changes-to-this-privacy-policy)
- [9. Governing Law & Contact](#9-governing-law--contact)

---

## 1. Information We Handle & Where It Lives

### A. Local Health Profile (`localStorage`)
If you choose to fill out the **Local Health Profile**, the app saves:
* **Full Name**
* **Email**
* **Age**
* **Gender** (*Female*, *Male*, *Other / Prefer not to say*)

These fields are stored locally in your device/browser `localStorage` to personalize profile display and highlight age or pregnancy-related warnings during drug lookups. Nothing from this profile is transmitted to external servers operated by the developer.

### B. App Preferences & Consent Flags (`localStorage`)
MediGuard AI also stores local preferences and state flags on your device, such as:
* Whether you have accepted the Terms & Conditions (`mediguard_terms_accepted`)
* Your selected emergency country (`mediguard_emergency_country`)

### C. No Account System or Ad/Analytics Tracking
MediGuard AI does not require account registration or password sign-in, and does not maintain a centralized user database for profile data.

---

## 2. How Information Is Used

Information handled by MediGuard AI is used strictly to:
* Display your profile details locally inside the navigation drawer and profile screen.
* Highlight relevant age or pregnancy/reproductive health cautions alongside public drug reference data.
* Remember your chosen emergency country and terms acknowledgment state.
* Launch external map searches when you explicitly request nearby hospitals.

---

## 3. Location Permissions & External Maps

* **Explicit Action Trigger:** Location access is requested only after you tap **Find Nearby Hospitals** and complete the in-app disclosure prompt.
* **No Background Location:** MediGuard AI does not request or use background location tracking.
* **No Location Storage by App:** Coordinates obtained for a lookup are used to open an external map search (such as Google Maps or your system browser) and are not stored or shared by MediGuard AI. If location is declined or unavailable, the app can fall back to a general nearby hospital search without coordinates.

---

## 4. External Data Sources & Third-Party Services

* **openFDA / External APIs:** When you look up drug information or use online features, your device makes network requests to public or configured endpoints (such as **openFDA**). Standard network metadata (such as your IP address and request headers) is handled under the policies of the respective network/API provider and your internet carrier.
* **External Links & Maps:** Opening `PRIVACY.md`, `Terms & Conditions.md`, or Google Maps hands off to your external browser or mapping application, which is governed by that third party's terms and privacy policy.

---

## 5. Data Retention, Deletion & User Controls

* **Delete Profile Data:** You can clear saved profile data at any time using **Delete Profile Data** inside the **Local Health Profile** modal, which removes the stored profile entry from `localStorage` and resets the drawer header to **Guest**.
* **Full Reset / Uninstallation:** Clearing app/site storage or uninstalling MediGuard AI removes locally stored `localStorage` data on that device.

---

## 6. Children's Privacy

MediGuard AI is an informational and educational reference tool and is not intended to collect personal data directly from children without appropriate parent or legal guardian involvement. If a parent or guardian believes personal information has been entered improperly on a shared device, they should delete the local profile entry immediately.

---

## 7. Security & Limitations

Because profile data is stored locally in `localStorage` on your device rather than in an encrypted cloud vault managed by MediGuard AI, physical or malware access to an unlocked device or browser profile could expose locally stored data. Keep your device locked and up to date.

---

## 8. Changes to This Privacy Policy

The developer reserves the right to update this Privacy Policy from time to time. Updates will be reflected by changing the **Last Updated** date above and publishing the revised `PRIVACY.md` in the repository.

---

## 9. Governing Law & Contact

This Privacy Policy is governed by the laws of **India**, with disputes subject to the jurisdiction of the courts of **India** (and in the event of a conflict between this Privacy Policy and `Terms & Conditions.md`, the Terms & Conditions govern as stated therein).

