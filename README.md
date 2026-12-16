# Lukut Quest AR (芦骨寻宝) · prototype

Location-based mobile AR exploration game prototype for Lukut, Port Dickson (Negeri Sembilan). Spots: Lukut Fort & Museum, Lukut Riverside, Lukut Old Town (bird's nest). Single `index.html` (three.js) plus `lukut-map.json`.

Play: https://junhao788.github.io/ar-quest-prototype/

- 3D map built from real Lukut streets, buildings, rivers and parks, with 3D landmarks at each spot
- Walk into range → open camera (AR) → swipe to throw an orb and catch
- Catching a spot's guardian draws an A / B / C badge; collect all three to redeem a gift
- Map camera: pinch to zoom, two-finger twist to rotate, drag to turn and tilt, double-tap to zoom, smooth follow while walking
- Map events: creatures spawn by area and time (Glowfin near the river, Tinbit around the fort, Swifty and Bao Bao in the old town, Lantern Pip at night); a limited-time golden creature appears somewhere in town every 20 minutes for 3× XP; a nearby-creature radar
- Route guidance along real roads to any spot or the event creature, with an animated path, distance and walking time; simulated mode walks the route
- Creature log with detail pages (story, where to find, caught and golden counts), 3 daily quests that reset at midnight, and a weekly leaderboard (demo data; needs a server for real players)
- Real camera, GPS and gyroscope work when opened over https on a phone; otherwise it falls back to simulated walking
- Levels and XP, orb count, wild creatures that dodge and flee, sound and vibration
- Day / night map by local time, compass to the nearest spot, first-run tutorial, AR on/off toggle
- English by default, with a Chinese toggle
- Each spot replayable every 24 h; redeem gives a scannable QR voucher with expiry and a staff hold-to-confirm step

Edit `LUKUT`, `SPOTS`, `CRE`, `GIFT`, `COOLDOWN_H` and `VOUCHER_DAYS` at the top of the script to change the district.

## Map data

Map data © OpenStreetMap contributors (ODbL), via Overture Maps. Credit is shown in the game.
