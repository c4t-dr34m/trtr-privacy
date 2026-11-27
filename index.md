# TrTr privacy policy

Last changed: 2026-11-27.

This policy covers TrTr for iPhone, Apple Watch, Android and Wear OS.

Developer: radovan paška

Contact for privacy questions: [trtr@dr34m.mobi](mailto:trtr@dr34m.mobi)

## In short

- TrTr has no account, no ads and no analytics, and it does not track you.
- Your rides and photos stay on your device and in your own backup. The developer cannot see them.
- Your position leaves the device only to ask a public transport service which vehicles are near you.
- Crash reports go to Google unless you turn them off.

## What TrTr keeps on your device

- **Rides.** The line, the vehicle, the stops, the times, and the position where you boarded and where you got off.
- **Photos** you take or choose for a ride.
- **Settings**, and the Golemio key if you entered one. The key is stored encrypted and is never backed up.
- **Ride traces.** A technical record of a tracked ride, used to improve how the app detects that you got off. A trace leaves the device only when you share it yourself.

You delete a ride or a photo in the app. Removing the app removes everything it keeps on the device.

## What leaves your device

### Your position, to public transport services

While you check in and while a ride is tracked, TrTr asks a public transport service for the vehicles near you.

- **Prague and its region.** TrTr sends the corners of a small area around your position to mapa.pid.cz, the map of Prague Integrated Transport. If you chose Golemio in Settings and entered your own key, the same request goes to Golemio, Prague's data platform, with your key.
- **Vienna.** TrTr asks Wiener Linien for the departures of the stop nearest to you, so the request names that stop.
- **Other cities.** TrTr downloads the city's public list of vehicle positions and finds the nearby ones on your device. Your position is not sent.

These requests carry the app's version and nothing else about you or your device. As with any request on the internet, the service sees your IP address. TrTr does not send your name, an identifier or your rides. Each service handles the requests under its own privacy policy.

### Crash reports, to Google

When the app crashes, TrTr sends a report to Google Firebase Crashlytics. This is on by default.

- A report holds where the code failed, the app and system versions, details of the device, the time, and an identifier of this installation of the app.
- A report never holds your rides, your position or your photos.
- Turn reporting off under Settings, Privacy, Share Crash Reports. When it is off, the app does not start Firebase at all.
- Google keeps crash reports for 90 days. Google's policy: https://policies.google.com/privacy

### Maps and place names

- **iPhone.** The map and the place names of rides outside Prague come from Apple. Apple receives the area you look at and the position a name is asked for.
- **Android.** The map comes from Google Maps, and place names come from the phone's own service, which is Google's on most phones. Google receives the area you look at and the position a name is asked for. The map also reports to Google how it is used: details of the device, your IP address, how you move the map, crashes of the map itself, and an identifier that does not name you.

### Reading vehicle numbers from photos

TrTr can read a vehicle's number from a photo. The photo is read on your device; TrTr sends it nowhere. On Android this uses Google's ML Kit, which reports to Google how the feature performs: details of the device and the app, an identifier of the installation, the size and format of the image, how long reading took, and error codes.

### Backup and sync

- **iPhone.** Rides, vehicles and photos sync through your private iCloud database. Only you can read it; the developer cannot.
- **Android.** If backup is on for the phone, Android backs up rides, vehicles, settings and photo thumbnails to your Google account. Full-size photos are not in that backup.

### The watch

The watch app and the phone app send rides to each other directly. Nothing goes to a server.

## Permissions

| Permission | What TrTr uses it for |
| --- | --- |
| Location, while the app is in use or a ride is tracked | Finding nearby vehicles and stops, and noticing that you got off. TrTr never asks for location in the background outside a ride. |
| Motion or physical activity | Noticing that you started walking after leaving a vehicle. |
| Camera | Taking a photo of a vehicle. |
| Notifications | Showing a tracked ride, and telling you that a ride ended. |

Every permission is optional. Without one, the part of the app that needs it does less, and the rest works.

## Sharing and selling

TrTr does not sell your data and shares it with nobody, beyond the requests described above.

## Children

TrTr is not directed at children and knowingly collects no data from them.

## Changes

A change to this policy is published on this page with a new date.
