# Her Safar
🔗 Live Website: https://chahat-gencoder.github.io/Her-Safer/

Women's travel safety web app built as a single-file HTML, CSS, and JavaScript application (`index.html`).

## Pages Included
- **Home:** Hero overview, SOS shortcut, safety pills, route preview, and feature cards
- **About:** Mission, 4-step workflow, and safety highlights
- **Login & Create Account:** Form validation, password show/hide, and `localStorage` session data
- **Add to Family:** Family contact management, `SAFE-1234` invite copy button, and WhatsApp/SMS alert targets
- **Plan Your Journey:** `From` and `To` inputs with geolocation support
- **Routes:** Green (safe) and Red (alternate/transit) Google Maps links to the same destination
- **SOS & Police Station:** Emergency helplines (`112`, `1091`, `108`, `1098`), Maps police station lookup, vibration/beep alert, and SOS history

## Quick Q&A Popup
The bottom-right button opens a fixed two-question guide (**Why Green?** and **Why Red?**) without microphone permissions.

## Run & Deploy
1. Place `index.html` and `README.md` in the repository root.
2. Open `index.html` locally in a browser, or enable **GitHub Pages** from **Settings -> Pages** (`main` branch, `/ (root)`).

## Disclaimer
This is a frontend web application using browser `localStorage` and direct device links for Google Maps, WhatsApp, SMS, and emergency calls (`112`, `1091`, `108`, `1098`). No backend server or paid SMS API is required to run it.
