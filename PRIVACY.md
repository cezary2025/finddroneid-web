# Privacy policy — FindDroneID

**Version:** 0.20.0  
**Date:** 22.12.2026

This document applies to FindDroneID 0.20.0 (package `pl.finddroneid.finddroneid`), including
the version installed from Google Play. Polish version (authoritative):
[PRYWATNOSC.md](PRYWATNOSC.md).

In short: the app has no accounts, ads or analytics. Detected drones, sessions
and settings stay on the phone. Only map tile requests go to the internet.

## Data the app processes

| Data | Source | Purpose |
|---|---|---|
| Phone location | Android system location services: GPS, network, the combined "fused" provider (location permission) | distance to drones, position on the map, comparing distance with signal strength in the trust assessment (on the phone) |
| Bluetooth and Wi-Fi signals nearby | radio scanning (started by the user) | detecting drones (OpenDroneID, DJI DroneID, French DRI) and optionally filtering phones and other nearby devices in live memory |
| Remote ID data | drone broadcast | drone serial number, manufacturer/model, position and height, operator position and ID |
| Names and colours given to drones | entered by the user | marking drones in the table and on the map |
| Phone heading | rotation sensor (compass), only while a drone window is open | arrows pointing to the drone and pilot; not stored |

Remote ID data is broadcast publicly by design (EU Regulation 2019/945,
ASTM F3411, French DRI). It may, however, include the position of the operator,
who is a natural person.

## Where data is stored

- Signals, positions and trails shown live (including detected phones and other
  devices when those filters are enabled) are kept only in the phone's memory
  while the app is running. They disappear when the app is closed (or after
  the CLEAR button).
- A session with recording enabled (started from the menu "Record session" or
  via auto-start) is saved to the app's local database (`sessions.db`): drones
  (serial number, operator ID, type, given name and colour), MAC addresses of
  all their transmitters, flight trails, operator positions, phone positions and
  events. Other devices (phones, Wi-Fi, others) are only counted; their
  addresses and names are not saved. Raw Remote ID frames are saved only when
  this option is enabled in settings.
- Saved sessions older than the configured period (30 days by default) are
  deleted automatically. The user can delete any session in the history;
  uninstalling the app deletes all of them.
- Session export (GPX, KML, CSV, JSON, ZIP) happens only on request: by sharing
  to an app the user chooses, or by saving to the Downloads/FindDroneID folder.
  A file for sharing is created in the app's cache.
- App settings (map style, flight direction line, filter, alerts, enabled
  sources) and the names and colours given to drones are stored in the app's
  private storage. A name and colour are tied to the drone's serial number or to
  a fixed transmitter MAC address; nothing is remembered for random addresses.
  At most 500 labels are kept; the oldest are removed.
- Downloaded offline maps are stored in the app's private storage until the
  user deletes them in "Offline maps" or uninstalls the app.
- Flight trails are written to a file only when the user chooses "Save trail".
  The KML/GPX/GeoJSON file is saved to the Downloads/FindDroneID folder and is
  then managed by the user.
- A zone file (GeoJSON or KML) chosen by the user in "Load zones" is copied to
  the app's private storage and is used only to draw zones on the map and to
  alert about a drone inside a zone. It can be removed in settings.
- The app does not create cloud backups and does not transfer data to a new
  device (backup rules exclude all files).

## What is sent to the internet

- Only map requests: to OpenFreeMap (light, terrain and dark maps and offline
  maps) and to Esri ArcGIS Online (satellite imagery). A request contains the
  coordinates of the map area being viewed or downloaded, the phone's IP address
  and the `FindDroneID/<version>` header. Drone and phone positions are not sent.
  These requests use HTTPS.
- The location QR code contains a Google Maps link; nothing is sent until
  another person scans the code and opens the link.
- The app contains no analytics, ads or crash reporting.

## Permissions

The app requests the required permissions once at startup; scanning only starts
when the user taps "Start", starts a recorded session from the menu, or enables
auto-start in settings.

| Permission | Reason |
|---|---|
| Location (precise) | phone position; Android also requires it for Wi-Fi and Bluetooth scan results |
| Nearby devices (Bluetooth) | BLE scanning for Remote ID and nearby signals |
| Wi-Fi (state and scanning) | reading Wi-Fi Beacon frames (OpenDroneID, DJI DroneID, French DRI) |
| Notifications | ongoing notification while scanning in the background, and alerts about new drones while the app is not on screen |
| Vibration | vibration on drone alert (can be turned off) |
| Foreground service | scanning with the screen off, only during a session started by the user |
| USB | reading from an ESP32 receiver module |
| Internet | maps and offline map downloads |
| Network state | "no internet" message and a warning about downloads over mobile data |

The app does not request background location access.

## Children

The app is not directed at children and does not knowingly process children's data.

## Changes to this policy

Changes are published in this file and in the privacy policy website repository:
<https://github.com/cezary2025/finddroneid-web>
(online version: <https://cezary2025.github.io/finddroneid-web/privacy.html>).

## Contact

Publisher: the author of the FindDroneID project
(<https://github.com/cezary2025/MyDroneID>). Privacy questions: open an issue in
the repository (<https://github.com/cezary2025/MyDroneID/issues>
or <https://github.com/cezary2025/finddroneid-web/issues>) or use the
e-mail address shown on the app's Google Play page.
