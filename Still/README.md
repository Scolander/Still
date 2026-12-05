# Still — Camera Studio

A free, privacy-first camera studio for the web, designed for a dark interface with restrained green accents.

## Features

- Photo capture and local session gallery
- Video recording with optional microphone audio
- Camera selection and resolution controls
- Mirror mode, fullscreen and Picture-in-Picture where supported
- Download and share captures where supported by the browser
- Progressive Web App installation and offline caching
- No account, analytics, or upload backend in this project

## Run locally

Camera access generally requires `localhost` or HTTPS. From this folder, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a supported browser and grant camera permission.

## Windows app

The current project is a web/PWA app. A dedicated Windows installer is a separate packaging step and is not included in this initial version.

## Credits and license

Still is a modified derivative of CamDesk, originally published by Michael Schwartz and distributed under the MIT License. The original MIT copyright and permission notice is preserved in `LICENSE.md`. This version's branding, interface styling, and project metadata have been adapted by Scolander. Third-party components remain subject to their respective licenses.

## Privacy

The app uses browser camera and media APIs. Captures are held locally in the active session and are not uploaded by this code. Browser permissions and support vary by platform.


### Still v0.1.1 fixes
- Replaced missing icon-font glyphs with clean text labels.
- Made the app Share action copy the current URL instead of opening the native share sheet.
- Changed capture sharing to a safe local export/download to avoid desktop Chromium share-sheet crashes.
- Increased muted-text contrast on dark surfaces.
