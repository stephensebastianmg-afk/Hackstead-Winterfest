# Hearth

Winter emergency coordination that keeps working offline. Built for Hackstead: Winterfest (theme: Winter Emergency Services).

Hearth lets neighbors check on each other, estimates how long a home stays safe without heat (the Cold Clock), and gives responders a ranked list of who needs help first.

## Views

- **Resident:** "I'm OK" and "I need help" check-ins, outage reporting with a live Cold Clock, a symptom check for hypothermia, frostbite, and carbon monoxide, and a home and car kit checklist.
- **Block captain:** assigned households with their Cold Clock and check-in status. Log a welfare check or flag a household as needing help.
- **Dispatch:** households ranked by urgency, each with the reasons for its rank. Dispatch only sees updates after a device syncs.

## How it works

- **Cold Clock:** Newton's law of cooling, `T(t) = Tout + (T0 - Tout) * e^(-t/tau)`. Tau is 5, 9, or 15 hours for poor, average, or good insulation. The result is shown as a range (tau +/- 25%) until the home reaches 50°F.
- **Escalation:** check-ins are expected every 2 hours. Neighbor reminder at 2 hours, captain at 4, dispatch at 6 or on a help request.
- **Priority score:** up to 50 for a short Cold Clock, up to 35 for medical dependence or limited mobility, 8 per missed check-in (max 24), 30 for a help request.
- **Offline:** actions are queued on the device and synced when it reconnects. A service worker caches the page so it opens without a connection.

## Built with

Plain HTML, CSS, and JavaScript. No build step, no dependencies, no backend. State is kept in `localStorage`.

## Run locally

Service workers need HTTP, so serve the folder instead of opening the file directly:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to GitHub Pages

1. Create a repository and add `index.html`, `sw.js`, and `README.md` to the root.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<username>.github.io/<repository>/`.

## Limitations

This is a front-end prototype. All households are fictional, and the "server" that dispatch reads from is simulated in the browser to demonstrate offline sync. A real deployment would need a backend, authentication, consent management for health and location data, and validation of the cooling model against real homes.

## Next steps

Warming-center map, SMS fallback for people without smartphones, device-to-device check-in sharing via QR codes, and pilots with community emergency response teams.
