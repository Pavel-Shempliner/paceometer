# Paceometer
A static, dependency-free GPS pace display. All location processing stays in the browser. The app stores drive summaries on the device without GPS coordinates, routes, analytics, accounts or external API calls.

## Deploy
Upload the contents of this directory to a static HTTPS host (GitHub Pages, Cloudflare Pages, or similar). On Android open the resulting HTTPS URL in Chrome, allow location access and use the browser menu to install/add to home screen. The service worker caches the app for subsequent offline use. The initial visit needs a network connection. Local file previews may not grant GPS permissions; use HTTPS for driving tests.

## Use
The initial reading is a labeled example, not live GPS. While parked, mount the phone, open the app and press Start GPS. The large number shows the time for 10 km at the current GPS speed in minutes and seconds. The analog dial labels evenly spaced speed positions with their paces, from 20 minutes at 30 km/h to 4 minutes at 150 km/h. The needle holds at either end outside that range. Keep the app visible; screen wake lock is requested when supported and may be released by the browser or OS. If speed data is missing, stale or GPS position accuracy is poor, the display is blanked. The app does not infer speed from position changes. No route, ETA or posted speed limits are retrieved.

Drive averages cover the current GPS session and stay visible when you press Stop GPS. Starting GPS again begins a new drive. The app estimates distance from successive valid speed readings and divides by the time covered by those readings. This includes measured stops and skips GPS gaps, time in the background, and the wait for the first fix. Average pace is the time for 10 km at that average speed.

## Drive history

Open **Drive history** to see completed drives, newest first. A drive is saved when its GPS session ends and it has a positive measured distance. Each entry shows the start time, average speed and pace, tracked time, and estimated distance. To remove one entry, choose **Delete** on that drive and confirm. The history is available offline in the same browser. Clearing the site's data removes it.

This is an experimental supplementary display, not a substitute for the vehicle speedometer. Do not operate the phone while driving. Test while parked or as a passenger first. Not tested on a physical phone or in a moving vehicle.
