# eKYC Customer Onboarding on Windows Python

Verify new customers during digital onboarding by matching a live selfie against the ID document photo.

A Windows (Python) starter for ekyc customer onboarding, built around the FaceOnLive SDK.

## Prerequisites

- Python 3
- Windows 10 or Windows 11
- The FaceOnLive Windows liveness package

## Use case notes

Digital onboarding has to prove that the person on camera is the person on the document. The live selfie is the capture and the document photo is the reference, so the match step can be added once your backend is in place.

## Files

```
windows-python-ekyc-onboarding/
├── README.md
├── .gitignore
├── app.py
├── requirements.txt
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Why this starter

- Remote account opening with a live selfie check
- Matching the selfie against the ID card or passport photo
- Blocking printed photos, screen replays and masks
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows), written in Python
- Includes a browser capture page in `frontend/` and a backend in Python

## Setup

1. Download the SDK files from [Face-Liveness-Detection-SDK-Windows releases](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
4. Start the on-premise SDK service on port 8093, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Create a virtual environment so the SDK dependencies stay isolated from other projects.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
