# [Issue Report] BHIM app not working due to Accessibility Service conflict

> **Note:** This Pull Request is submitted as a bug/issue report because GitHub Issues are disabled on `skvalex/callrecorder`.

## Summary
The **BHIM** (Bharat Interface for Money) UPI app stops working / refuses to launch or operate when Call Recorder's Accessibility Service is enabled on Android.

## Problem Details
- **Affected App:** BHIM (UPI app)
- **Trigger:** Enabling Call Recorder's Accessibility Service in Android Accessibility settings.
- **Behavior:** BHIM detects active Accessibility Services (often flagged by banking/UPI apps for screen-reading / overlay security) and blocks access or prompts the user to disable the Accessibility Service before continuing.
- **Workaround:** Manually disabling Call Recorder's Accessibility Service allows BHIM to work, but breaks Call Recorder's accessibility-dependent functionality.

## Request
Please investigate whether Call Recorder can avoid triggering BHIM's accessibility restriction (e.g., adjusting accessibility service flags/capabilities, or providing an option/workaround to temporarily pause or bypass accessibility checks for banking/UPI apps).
