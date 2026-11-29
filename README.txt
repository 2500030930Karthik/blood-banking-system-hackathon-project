LIFELINE BLOOD BANK — FRONTEND HACKATHON BUILD

FILES
- login project.html : demo login with CAPTCHA
- index.html         : dashboard
- donor.html         : donor registration
- Receiver.html      : blood inventory request
- emergency-finder.html : emergency request + smart donor matching
- inventory.html     : stock overview
- styles.css         : shared responsive design

RUN
1. Extract the ZIP.
2. Keep all files in the same folder.
3. Open the folder in VS Code.
4. Start Live Server from index.html (recommended).
5. Register a donor with a blood group, city and state.
6. Open Emergency Finder and search using the same blood group, city and state.

IMPORTANT DEMO NOTES
- Frontend only: uses browser LocalStorage, not a server/database.
- Data is local to the same browser and origin.
- Donor registration adds one demonstration inventory unit.
- Emergency matching is exact blood group + city + state. It identifies potential contacts only; it does not establish medical compatibility or donor eligibility.
- Emergency requests are saved locally. No real SMS/WhatsApp/hospital alerts are sent.
- Demo login is not secure authentication. Do not use real passwords.
