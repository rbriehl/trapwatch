# Trap Watch

Trap Watch is a web app for your phone. It gives you a warning when you come near a speed trap location that you or other persons saved before.

**Live app:** https://rbriehl.github.io/trapwatch

![Trap Watch icon](apple-touch-icon.png)

---

## 1. What the app does

- It shows a radar screen. You are at the center. Saved trap locations show as red dots.
- It uses the GPS of your phone to find your location, speed and direction.
- When you are near a saved trap and you drive toward it, the app:
  - shows a red banner: **SPEED TRAP AHEAD · distance**
  - makes three beeps
  - speaks "Speed trap ahead" and the distance
- You save a new trap location with one tap: **Mark trap here**.
- You can export your saved locations to a file and send the file to other persons. They import the file, and their app warns them at the same locations.

## 2. What the app does NOT do

- **The app does not detect police radar or laser.** A phone does not have a receiver for the K-band or Ka-band radar frequencies. The app only uses saved GPS locations.
- The app does not share locations automatically. There is no server. You must export and import files to share.
- The app does not operate in the background on iPhone. Keep the app open on the screen.

> **Legal note:** Radar detectors are illegal in passenger vehicles in Virginia and Washington, D.C. Trap Watch is not a radar detector. It is a GPS location reminder, the same as the speed trap reports in Waze. Obey all speed limits.

## 3. Safety

- **Do not operate the phone while you drive.** Set up the app before you start the vehicle.
- Attach the phone to a dashboard mount.
- Let a passenger push **Mark trap here**, or push it only when the vehicle is stopped.

---

## 4. Install the app on iPhone

1. Open the **Safari** app. Do not use the browser inside other apps (for example, Etsy or Claude).
2. Type `rbriehl.github.io/trapwatch` in the address bar. Push **Go**.
3. Push the **⋯** button (or the **Share** button: a square with an up arrow).
4. Push **Share** if it shows.
5. Scroll down. Push **Add to Home Screen**.
6. Keep **Open as Web App** on. Push **Add**.
7. Find the radar icon with the name **Trap Watch** on your home screen.

## 5. Install the app on Android

1. Open **Chrome**.
2. Go to `rbriehl.github.io/trapwatch`.
3. Push the **⋮** menu.
4. Push **Add to Home screen** (or **Install app**).

---

## 6. Use the app

### 6.1 Test the app (demo drive)

1. Open Trap Watch.
2. Make sure that the phone is not on silent mode.
3. Push **Demo drive**.
4. Watch the radar. The app moves you north at 65 mph past three test locations.
5. Make sure that you get three warnings (banner, beeps and voice).
6. Push **Stop demo**.
7. Push **Delete** on each "Demo spot" in the **Saved traps** list.

### 6.2 Drive with the app

1. Attach the phone to the mount.
2. Open Trap Watch.
3. Push **Start driving**.
4. When the phone asks for location access, push **Allow While Using App**.
5. Make sure that the top-right corner shows **GPS ±… ft**.
6. Keep the app open on the screen. The app keeps the screen on.
7. To stop, push **Stop**.

### 6.3 Save a trap location

1. When you see a speed trap, let a passenger push **Mark trap here**.
2. The app saves your current location and direction.
3. The app shows "Trap saved".

### 6.4 Delete a trap location

1. Find the location in the **Saved traps** list.
2. Push **Delete**.

### 6.5 Share locations with other persons

**Send your locations:**

1. Push **Export**.
2. The phone saves the file `trapwatch-spots.json`.
3. Send the file by text message or email.

**Receive locations:**

1. Save the file that you receive.
2. Open Trap Watch. Push **Import**.
3. Select the file.
4. The app shows how many locations it added. The app does not add a location that is less than approximately 100 ft from a location you already have.

### 6.6 Settings

| Setting | Values | Function |
|---|---|---|
| Warn me at | ¼ mile, ½ mile (default), 1 mile | The distance at which the warning starts |
| Scope range | 1 mile, 2 miles (default), 5 miles | The distance from the center to the edge of the radar screen |
| Voice alerts | On (default), Off | Turns the spoken warning on or off |

---

## 7. How the app works (technical)

### 7.1 Components

| Component | Description |
|---|---|
| `index.html` | The full app: HTML, CSS and JavaScript in one file. There are no libraries and no build step. |
| `manifest.json` | The web app manifest. It sets the name, icon and full-screen mode. |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | The home screen icons. |

### 7.2 Location

- The app uses `navigator.geolocation.watchPosition` with high accuracy.
- Each GPS update gives latitude, longitude, speed and heading.
- If the GPS heading is not available (for example, at low speed), the app calculates the heading from the last two positions.
- The app converts speed from meters per second to miles per hour.

### 7.3 Distance and direction

- The app calculates the distance to each trap with the **haversine formula**. It uses an Earth radius of 3,958.8 miles.
- The app calculates the bearing (compass direction) from your position to each trap.

### 7.4 Warning logic

The app gives a warning when **all** of these conditions are true:

1. The trap is at the "Warn me at" distance or nearer.
2. The trap is ahead of you. The bearing to the trap is less than 50° from your heading.
3. The app did not give a warning for this trap on this pass.

The app gives a warning for the nearest trap that agrees with these conditions.

**Reset:** When you are more than 1.6 × the warning distance from a trap, the app resets that trap. The app can then give a warning again on the next pass.

**Why the "ahead" check:** It stops warnings for traps that are behind you or on the other side of the road in the opposite direction.

### 7.5 Radar screen

- The radar is drawn on an HTML `<canvas>` and updated with `requestAnimationFrame`.
- The screen is **heading-up**: the top of the screen is the direction you drive. Before you have a heading, the screen is **north-up**.
- A sweep line turns approximately once every 2.6 seconds. When the sweep passes a trap, the red dot becomes bright and then fades.
- The yellow dashed circle shows the warning distance.
- If the phone has "Reduce Motion" on, the sweep does not turn.

### 7.6 Alerts

| Alert | Method | iPhone | Android |
|---|---|---|---|
| Banner | CSS | Yes | Yes |
| Beeps | Web Audio API (1,150 Hz, 3 beeps) | Yes | Yes |
| Voice | Web Speech API (`speechSynthesis`) | Yes | Yes |
| Vibration | `navigator.vibrate` | No | Yes |
| Screen stays on | Screen Wake Lock API | Yes (iOS 16.4 and later) | Yes |

### 7.7 Data storage

- The app saves trap locations in the browser `localStorage` on your phone only. The key is `trapwatch.v1`.
- Each location has: `id`, `lat`, `lon`, `dir` (heading in degrees), and `at` (date and time).
- No data goes to a server. If you delete Safari website data, you also delete your saved locations. Export a copy first.

**Export file format:**

```json
[
 {
  "id": "m4x9k2",
  "lat": 38.873041,
  "lon": -77.299612,
  "dir": 0,
  "at": "Dec 18, 3:52 PM"
 }
]
```

### 7.8 Hosting

- GitHub Pages hosts the app from the `main` branch, root folder.
- GitHub Pages gives an HTTPS address. Phone browsers give GPS access only to HTTPS pages.
- When you push a change to `main`, the live app updates in approximately 1 to 2 minutes.

---

## 8. Limits

- **iPhone background:** iOS stops web apps when you lock the phone or open a different app. You get no warnings then. Keep the app open.
- **GPS accuracy:** Normal accuracy is 15 to 50 ft. In tunnels and between tall buildings, accuracy can decrease.
- **Old locations:** A trap location does not expire. Delete old locations manually.
- **No live sharing:** Persons do not see your new locations until you export and they import.

## 9. Troubleshooting

| Problem | Cause | Remedy |
|---|---|---|
| "GPS blocked" | Location access is off | iPhone: **Settings → Privacy & Security → Location Services → Safari Websites → While Using the App** |
| No sound | Phone is on silent | Set the ring/silent switch to ring. Increase the volume. |
| No voice | Voice alerts is Off | Set **Voice alerts** to **On** |
| No "Add to Home Screen" | You are in a browser inside an app | Open the link in the **Safari** app |
| Gray "T" icon | Old icon in cache | Delete the home screen icon. Reload the page in Safari. Add it again. |
| Saved locations are gone | Safari website data was deleted | Import your last export file |

## 10. Architecture

### 10.1 System view

Trap Watch is a static, client-only web app. All logic runs in the phone browser. There is no back end, no database server and no account.

```mermaid
flowchart LR
  subgraph GH["GitHub"]
    R["Repo rbriehl/trapwatch<br/>branch main"] -->|push triggers| A["pages-build-deployment<br/>(GitHub Actions)"]
    A --> P["GitHub Pages<br/>HTTPS static host"]
  end
  subgraph Phone["Phone (Safari / Chrome)"]
    UI["index.html<br/>UI + logic"]
    LS[("localStorage<br/>trapwatch.v1")]
    GPS["Geolocation API"]
    OUT["Web Audio · Speech · Vibrate · Wake Lock"]
  end
  P -->|HTTPS download| UI
  GPS -->|position, speed, heading| UI
  UI <-->|save / load traps| LS
  UI --> OUT
  UI -->|Export JSON file| F["trapwatch-spots.json"]
  F -->|text / email| Other["Other phone<br/>Import"]
```

### 10.2 Runtime modules (inside `index.html`)

| Module | Function |
|---|---|
| Storage | Loads and saves the trap list in `localStorage`. All access is in `try/catch`. |
| Geo math | `dist()` (haversine) and `bearing()`. |
| Location input | `startGPS()` for real GPS. The demo timer for a simulated drive. Both send data to `onFix()`. |
| Fix handler `onFix()` | Updates position, heading and speed. Calls `check()` and `renderList()`. |
| Warning engine `check()` | Finds the nearest trap that is ahead and in range. Starts the alerts one time for each pass. |
| Alerts | `beep()`, `say()`, `navigator.vibrate`, the red banner. |
| Radar renderer `draw()` | Draws the scope, the sweep and the trap dots on a canvas, 60 times each second. |
| List and file I/O | Shows the saved traps. Export and import of JSON files. |

### 10.3 Data flow for one GPS update

```mermaid
sequenceDiagram
  participant G as GPS
  participant F as onFix()
  participant C as check()
  participant A as Alerts
  participant D as draw() loop
  G->>F: lat, lon, speed, heading
  F->>F: update pos, heading, mph
  F->>C: evaluate traps
  C->>C: distance ≤ warn AND bearing within 50° AND not alerted
  alt trap found
    C->>A: banner + 3 beeps + voice
  end
  D-->>F: reads pos and heading on next frame
```

### 10.4 Design decisions

| Decision | Reason | Trade-off |
|---|---|---|
| One HTML file, no framework | Easy to host, read and change. No build step. | Less structure if the app becomes large. |
| Static hosting (GitHub Pages) | Free. Gives HTTPS, which GPS needs. | No server, so no live sharing. |
| `localStorage` for data | Private. Works offline. | Data stays on one phone. Can be deleted with browser data. |
| File export/import for sharing | No server and no accounts. | Sharing is manual and not live. |
| Web app, not native app | No App Store and no developer account. | No background operation on iPhone. |

---

## 11. Tool stack

### 11.1 Runtime (what the app uses)

| Item | Use |
|---|---|
| HTML5, CSS3, JavaScript (ES2020) | All app code. No libraries. |
| Canvas 2D API | Radar screen |
| Geolocation API | Position, speed, heading |
| Web Audio API | Beeps |
| Web Speech API | Spoken warnings |
| Screen Wake Lock API | Keeps the screen on |
| Vibration API | Vibration (Android only) |
| Web Storage (`localStorage`) | Saved trap locations |
| Web App Manifest, `apple-touch-icon` | Home screen install and icon |

### 11.2 Build, test and deployment

| Tool | Use |
|---|---|
| Claude (Anthropic), Opus 5.5, in the Claude app | Requirements discussion, design, code, test, README. Voice and chat. |
| Playwright with headless Chromium | Automated test of the demo drive (alert triggers, no script errors) and screenshots |
| Python with Pillow | Resizes the generated icon to 180, 192 and 512 px |
| Git | Version control |
| GitHub | Code repository |
| GitHub Pages and GitHub Actions (`pages-build-deployment`) | HTTPS hosting and automatic deployment from `main` |

### 11.3 Test record

| Test | Method | Result |
|---|---|---|
| Demo drive past 3 traps at 65 mph | Playwright, 400 × 900 viewport | Warning given at each trap. No JavaScript errors. |
| Layout at phone width | Screenshot review | No horizontal scroll. Controls 48 px or more. |
| Pages deployment | GitHub Actions run status | `completed / success` |
| Home screen install | iPhone, Safari | Icon and full-screen mode correct |
| Real GPS drive | Not done yet | Open item |

---

## 12. Attribution and AI use

This app was designed and coded with **Claude (Anthropic)** in the Claude app, with Russ Riehl as product owner and reviewer. Russ set the requirements, made the decisions (crowd-sourced GPS alerts instead of radar detection, GitHub Pages hosting) and did the iPhone installation test.

| Item | Made by |
|---|---|
| Requirements and decisions | Russ Riehl |
| `index.html`, icons, `manifest.json` | Claude, reviewed by Russ |
| Automated test | Claude |
| README | Claude, reviewed by Russ |
| Device test on iPhone | Russ Riehl |

---

## 13. Possible future changes

- A shared server (for example, Supabase or Firebase) so that all users see new locations immediately.
- Locations that expire after a set time.
- A native iOS app for warnings in the background with the screen locked.
- Warnings that use the heading saved with each trap, so that a trap only warns in one direction of travel.
