# Honda CR-V Service Tracker

A small, offline-capable Progressive Web App for the 2014 Honda CR-V 1.6 i-DTEC.

## Included starter information
- Current mileage: 98,000 miles
- Approximate last oil/filter change: 95,000 miles, September 2026
- Oil: Westway Honda-specific 0W-30
- Oil filter: MAHLE
- MOT record: July 2026 at approximately 91,000 miles
- Suggested planning target: 101,000 miles (6,000 miles after the estimated oil change)

The 101,000-mile figure is a planning reminder, not a replacement for Honda's official service schedule. Confirm the precise oil specification in the owner's handbook.

## Install on iPhone
This package must first be hosted on an HTTPS website. A local HTML file cannot be installed as a proper offline Home Screen web app on iPhone.

1. Upload all files in this folder to a static HTTPS host (for example, a private GitHub Pages site or another static web host).
2. Open the hosted `index.html` URL in Safari on your iPhone.
3. Tap Share, then **Add to Home Screen**.
4. Enable **Open as Web App** if that option appears, then tap Add.

## Data
Entries are stored locally in the browser on the iPhone. Use Vehicle → Export backup regularly. If you clear Safari website data or change phones, import your backup to restore the records.

## Notes
- This starter app does not send push notifications or connect to the DVLA.
- Add your actual MOT expiry date and road-tax date as reminders once confirmed.
- The app is a maintenance log, not a diagnostic tool.
