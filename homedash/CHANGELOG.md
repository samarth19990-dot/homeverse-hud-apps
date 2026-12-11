# Changelog

## 0.21.2

- Jarvis is heard on iPhone and inside the Home Assistant app. Replies on iPhone and iPad now play as an audio file made by Home Assistant's text-to-speech (Piper, Google Translate or Home Assistant Cloud), which plays on the loudspeaker even in Silent mode. The browser's own voice is still used on other screens, and as a backup. Choose per screen under 🎙 Hands-free → Speak with.
- The assistant picks a text-to-speech engine that actually works: Piper first, then Google Translate, then Home Assistant Cloud, and it skips engines that are unavailable.

## 0.21.1

- Spoken replies are now heard on iPhone and iPad. Right after the microphone was in use, Safari was playing the answer through the quiet earpiece (or muting it with the silent switch). The screen now switches back to the loudspeaker before it talks, waits a moment for the microphone to let go, and tries again if the first attempt makes no sound. Announcements pause the wake word while they play.
- Hands-free no longer makes the dashboard laggy. The wake word model now runs in a background worker instead of on the page, so drawing the house never waits for it, and a slow phone skips audio rather than piling it up. The "Say Hey Jarvis" button no longer blurs the 3D view behind it on every frame.

## 0.21.0

- Hands-free voice. Say "Hey Jarvis" to the wall screen and just talk: no tap needed. Turn it on per screen in the assistant → 🎙 Hands-free. The wake word is heard by a small model running on the screen itself, so nothing leaves it until you say the name. Then the screen's own speech recognition (on iPad, Apple's) hears your request.
- A full-screen conversation: a glowing orb listens, thinks and talks, shows what you said and the answer, and keeps listening for a follow-up so you can talk back and forth. Tap anywhere or × to stop.
- The assistant now has a name and a personality. It's called Jarvis by default; the owner can rename it. It greets you by name and says how the house is ("how are you"). "Good morning" gives a briefing: weather, today's calendar, timers, the shopping list and anything left open. If you have a Good morning routine, that runs too. It also tells jokes.
- Family memory. "Jarvis, remember that Mia's birthday is May 3", "where are my keys?", "forget that". Things about you stay yours; things about the house are shared with the family. Everything is kept only on your hub. See it, add to it and delete it under 🎙 Hands-free → What Jarvis remembers.
- Announcements: "tell everyone dinner is ready" or "tell Mia to come downstairs" speaks on every wall screen, and on the HomePods you pick. Welcome-home greetings: when someone arrives, the wall screens say hello by name.
- HomePods and other speakers can speak the answers through Home Assistant (choose per screen: this screen, a speaker or both). HomePods can't listen: Apple keeps their microphones for Siri.
- Pick the voice on each screen. On iPad, download a Premium or Enhanced voice (Settings → Accessibility → Spoken Content → Voices) for the most natural sound. You can change its speed too.
- Your own wake word: upload a model trained with the free livekit-wakeword tool (for example "Hey Homeverse").
- ChatGPT as the backup AI: keep the free OpenRouter model as the main one, sign in with ChatGPT as well, and ChatGPT answers whenever the free model is busy.
- Hands-free needs the dashboard to be opened from its https address (the Home Assistant app, Nabu Casa or Tailscale https link), because browsers only allow the microphone on secure pages.

## 0.20.4

- Rooms Board is calmer and more immersive. The glow is softer, the darker edges draw you in, and rooms with lights on breathe gently.
- Power cells that are on now glow from inside (orange ring and icon) instead of being solid orange. Brightness segments and buttons are toned down too.

## 0.20.3

- Rooms Board has a new futuristic look: black glass cards with cut corners, ember-orange glow and a faint grid behind. Rooms with more lights on glow brighter.
- The phone-style switches are gone. Each device now has an octagonal power cell that lights up orange when it's on.
- Brightness is now a row of ten angled segments: tap one to set the light to that level (it turns the light on if it's off).
- Updates now build reliably for every kind of hub (Raspberry Pi included).

## 0.20.2

- New dashboard: Rooms Board. Every room is a card with all of its devices as real controls: on/off switches, a brightness slider for each light that's on, + and − for thermostats, and Lock/Unlock or Open/Close for doors (PIN where needed). Warm cream and terracotta, whatever theme you pick.
- Each card shows the room's temperature, humidity, whether someone's there and how many things are on, with Lights on / Lights off for the whole room. The more lights are on, the warmer the card glows.
- Tabs for All rooms, Active now, each floor and your ★ favourites. Cards flow in columns, so nothing scrolls sideways.
- Top bar: locks, alarm, power now and "All lights off"; your scenes sit along the bottom.
- Customize: order rooms by most active, floor or name; roomy or compact cards; show sensors in each room.

## 0.20.1

- New dashboard: Family Pinboard. A cork board for the whole family, with its own warm paper-and-cork look whatever theme you pick.
- Sticky notes for who's home and the weather (with + and − for the thermostat), a wall calendar with this month's events and bills, and a bills receipt where a tap crosses a bill off as paid.
- Light magnets: tap a room to switch its lights, or "All off". A doors clipboard locks and unlocks (with your PIN where needed), plus "Lock up for the night".
- Camera prints (the camera with motion first), a car luggage tag, scenes and "Today at home".
- Family notes: tap "Pin a note", write it and pick a colour. Everyone in the family sees it on their board, and anyone can take it down.
- Customize: cork, green felt or fridge-door background; 0, 2 or 4 camera prints; family notes on or off.

## 0.20.0

- Two new dashboards, each with a look of its own whatever theme you pick. Choose yours in Profile → Dashboard or from the layout button; it follows you to every screen you sign in on.
- Security Desk: a wall of your cameras (stills or live video, 4 to 12 of them, you pick which), the alarm with Disarm / Home / Away, every door and lock, the doorbell with View · Talk and Unlock, smoke, leak and window sensors, and a timeline of today's detections (from AI watch when it runs). Black, white and signal red.
- Cockpit: an aircraft-style panel. Warning lights across the top for garage, locks, alarm, doors, leaks, batteries, motion, lights and car; three big gauges you choose (power, inside, outside, car battery, bill, people home); a switch panel for lights; a display with Rooms, Cameras, Energy, Calendar and Log; and a master caution list with Acknowledge and Secure house.
- Frames stays. Living Plan, Orbit, Day River and Storyline are gone; if you had one picked you're back on Classic.

## 0.19.1

- New AI watch (Security → AI watch): optional camera recognition that runs entirely on your hub. No picture, face or result leaves your home. It is off until you turn it on.
- Pick what to watch for: Intruder, Someone is here, Loitering, Pets, Vehicles and Possible fall (elder care). For each one, choose the cameras (one or many), when it runs (always, for a set time, when the alarm is armed, at night or on a schedule) and what happens (keep a record, notify phones or an urgent alert).
- Possible fall: a critical phone alert with an "I'm on it" button. If nobody answers, it texts and then calls your emergency contacts through your own Twilio account. It is not a medical alert service and never calls 911.
- What it saw: a timeline of events with the picture, kept for 7 days by default (you choose 1 to 90).
- Try a camera now: see what the model recognises in a camera's current picture.
- Add accessories → Scan a code: scan the QR code with the camera, take a photo of it (works on any tablet, no https needed), or type it. Matter, HomeKit, Z-Wave SmartStart and Zigbee install codes are recognised by themselves.
- Matter: pair a brand-new device, or one already in Apple Home, Google Home or Alexa with its share code.
- New Zigbee & Z-Wave tab: open the Zigbee network (ZHA or Zigbee2MQTT) or start Z-Wave pairing, approve security and enter the device PIN right on the dashboard, and see each new device as it joins.
- New Radios tab: which networks Home Assistant runs (Matter, Bluetooth, Thread, ZHA, Zigbee2MQTT, Z-Wave), what's missing and what to plug in, and which Thread network new devices join (Home Assistant's own or your Apple TV / HomePod one).

## 0.19.0

- Five new dashboards, each built differently (not just new colours). Pick yours in Profile → Dashboard or from the layout button; it follows you to every screen you sign in on.
- Living Plan: every floor drawn flat as an architect's plan, side by side. Rooms glow by lights, temperature, motion or power, and every device is a dot you tap right on the plan.
- Orbit: your rooms orbit the home like planets (they glow when lights are on and pulse with motion). Tap a room and its devices orbit it instead.
- Day River: one timeline across the screen: what happened at home, the sun and sky, power, and the calendar and bills ahead. Swipe to travel in time.
- Storyline: the house in plain sentences ("The garage door is open"); every highlighted phrase is a control, with suggestions beside it.
- Frames: one big card at a time (clock, security, climate, power, lights, what's next, cameras, cars, scenes), like a picture frame; turns by itself on a quiet wall.
- Customize each one (what it shows, the order, how it colours rooms, text size, how often Frames turns), saved with your profile. Every theme works with every dashboard.

## 0.18.0

- Themes: pick your own look in Profile → Look. It follows you to every screen you sign in on, and a wall tablet keeps its own.
- Living Sky follows the real sky outside (dawn, noon, golden hour, dusk, night) and tints with clouds, snow and storms.
- Aurora Pulse: slow northern lights behind the dashboard that turn from calm teal to magenta as the house draws more power.
- Blueprint (architect's drafting paper; switches the 3D house to its Blueprint map), Ember Command (amber command deck) and Daylight Glass (a bright light theme).
- For comfort and access: Graphite Pro (flat, lightest on older tablets), High Contrast (black, white and yellow, larger text) and Night Red (dim red for bedrooms).
- Optional automatic switch at sunrise and sunset between a day theme and a night theme.

## 0.17.11

- The dashboard stays awake: the night clock screen is off unless you turn it on (Profile → Night mode).

## 0.17.10

- Viewer accounts and view-only links never see cameras (no pictures, live views, doorbell or intercom) or the calendar; the server refuses them.

## 0.17.9

- New Viewer (look only) accounts: create them yourself in Settings → Family with a password and an optional time limit; they can browse but never control anything, and the calendar, bills, cars and assistant stay hidden.
- View-only share links that expire (15 minutes to 24 hours), with cameras optional and listen-only.
- From the public web address (Tailscale Funnel or a Cloudflare tunnel), only Viewer accounts can sign in and nothing can be changed.

## 0.17.8

- Release notes for every version now show in Home Assistant's update dialog and on each release.

## 0.17.7

- Sharper 3D house: renders at your screen's full resolution, with crisper siding and roof textures and finer shadows.
- The house keeps its own colours at night: a gentler night lift and a darker roof that no longer washes out.
- Govee roofline lights follow each segment's live colour and brightness, including while an effect is running.

## 0.17.6

- Connect a car: BMW CarData and VW Group now say that US cars can't connect yet.

## 0.17.5

- Connect a car: the VW Group plugin shows Sign in once it's installed.

## 0.17.4

- Calendar, Security and Cars each get their own tab; cards no longer squeeze side by side.
- The tab bar scrolls sideways when the tabs don't fit.
- Cars tab: new "+ Connect a car" lists every major brand with its Home Assistant sign-in (built-in or community add-on).

## 0.17.3

- Doorbell camera drawn on the correct side of the front door.
- More detailed street-parked SUV model.

## 0.17.2

- Rooms & places editor: rename rooms, add your own and place them on the map (required names for LiDAR scans).
- Night look setting (Map → Night): Clear, with a roof outline against the sky, or Natural.
- Outdoor cameras are drawn black; a separate curb check finds a car parked on the street.

## 0.17.1

- Side cameras sit under the lower roof.

## 0.17.0

- Outdoor cameras appear on the 3D house at their real spots, with live floodlight beams and a motion light; tap one to open its feed.
- A car parked at the street curb is detected from the camera and shown on the map.

## 0.16.9

- Full-screen map: big lock, garage and alarm dials in a side column.
- The map returns to the outside view after one minute without a touch.

## 0.16.8

- Picking a room shows only that room's accessories and tabs; the status summary has its own line.

## 0.16.7

- Garage doors roll and front and deck doors swing on the 3D house when they open or close.

## 0.16.6

- Intercom Unlock falls back to a working twin lock when the linked lock is offline.

## 0.16.5

- PIN keypad shows above full-screen layouts.
- Listen and Talk buttons on the intercom and every live camera.
- The doorbell pop-up watches every ding sensor.

## 0.16.4

- Full-screen 3D touch fix.

## 0.16.3

- Built-in self-test for installers.

## 0.16.2

- Fix for fans that turned themselves back on when switched off.

## 0.16.1

- Camera view setting per camera (Auto, Always live, Snapshot, Off until tapped).
- Doorbell intercom call with Unlock behind your PIN; it hangs up when the door opens.

## 0.16.0

- Panels menu: Auto, Show or Hide each panel and change their order. Auto hides panels your home has no data for.

## 0.15.4

- New HOMEVERSE HUD branding with the version number in the corner.

## 0.15.3

- Motion sensors are folded into their rooms.
- Owner Accessories tab with inline rename and room picker.
