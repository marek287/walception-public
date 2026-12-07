# Privacy Policy for Walception

**Effective Date:** November 20, 2026  
**Last Updated:** November 20, 2026  
**Application:** Walception (Package: `com.walception.app`)  
**Developer Contact:** [walception@proton.me](mailto:walception@proton.me)

---

## 1. Introduction

Walception ("we", "our", or "the app") is a mobile and desktop management application designed for Inner Range Inception integrated security and access control systems. 

Your privacy and the security of your premises are our utmost priorities. This Privacy Policy describes how Walception handles user data, security credentials, and diagnostic information in full compliance with the Google Play Developer Policy and global data protection regulations (including GDPR).

---

## 2. Zero Third-Party Tracking

Walception is committed to complete transparency and privacy:
- **No Third-Party Analytics:** We do not use Google Analytics, Firebase Analytics, Meta Pixel, or any behavioral tracking software.
- **No Advertisements:** The app contains zero advertisements and no third-party advertising SDKs.
- **No Cloud Data Brokerage:** We do not sell, rent, monetize, or transmit your personal data, credentials, or access control records to any third-party servers.

---

## 3. Data We Process and How It Is Handled

### A. Authentication Credentials & Controller Connections
- **What is collected:** Controller Serial Number / IP address, API username, password (transient, in-memory only), session token, and custom controller labels.
- **Where it is stored:** Strictly on your local device within the application's sandboxed storage (`localStorage` / app-private storage). **Passwords are never persisted to disk.** "Remember Me" stores only the Inception session token (`LoginSessId`) per saved controller profile so that each device restores its own session. If the session expires, the password is requested again. The saved controllers list contains only serial number, username, and user-assigned labels — no passwords.
- **How it is transmitted:** Directly from your device to your Inner Range Inception controller:
  - In local network mode: Directly to your controller's local IP address over HTTP/HTTPS.
  - In remote mode: Via Inner Range's official, end-to-end encrypted SkyTunnel relay service (`https://skytunnel.com.au`).

### B. Access Control & Review Event Logs
- **What is processed:** Real-time event review logs (door access granted/denied, security area arming/disarming, alarm triggers, and user badges).
- **Where it is stored:** Processed in real time in volatile memory (RAM) and cached locally on your device using a Stale-While-Revalidate (SWR) cache to enable instant 0ms offline loading.
- **Access:** Only authenticated users connected to their respective controllers have access to these logs on their own devices.

### C. Diagnostic & Crash Logs
- **In-App Diagnostic Buffer:** The app maintains a short, circular in-memory buffer of the last 100 diagnostic events to troubleshoot network and API connectivity issues.
- **Automatic Data Sanitization:** All passwords, API tokens, authorization headers, and session IDs are automatically redacted (`[REDACTED]`) before being recorded in the diagnostic buffer.
- **User-Initiated Bug Reporting:** Diagnostics logs are only transmitted if you explicitly choose to click "Email Bug Report" or "Copy Logs" within the app to contact our support team at [walception@proton.me](mailto:walception@proton.me).

---

## 4. Device Permissions

Walception requests only the minimal permissions required for core functionality:
- **Internet / Network Access (`android.permission.INTERNET`, `ACCESS_NETWORK_STATE`):** Required to connect to your local Inception controller or the SkyTunnel gateway.
- **Notifications (optional):** To alert you of security alarm triggers or exit delay countdowns when enabled.

---

## 5. Data Retention and Deletion

You maintain complete control over your data:
- **Instant Deletion in App:** You can remove individual controller profiles, clear cached data, or remove all saved controllers at any time via the login screen or device switcher.
- **Complete Uninstall Deletion:** Uninstalling the Walception app immediately and permanently purges all local storage, cached credentials, and event logs from your device.
- **Server-Side Data:** Because Walception does not operate an external user database, deleting the app or clearing storage leaves zero footprint on any external cloud server.

---

## 6. Children's Privacy

Walception is an enterprise and residential security management tool intended for authorized operators and property managers aged 18 and older. It does not solicit or collect information from children.

---

## 7. Changes to This Policy

We may update this Privacy Policy from time to time to reflect operational or regulatory updates. Any changes will be published at this public URL with an updated "Effective Date".

---

## 8. Contact Us

If you have any questions, suggestions, or concerns regarding your privacy or data security in Walception, please contact:

**Walception Support**  
Email: [walception@proton.me](mailto:walception@proton.me)
