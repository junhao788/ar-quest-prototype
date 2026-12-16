# Lukut Quest AR (卢骨寻宝) · prototype

Location-based mobile AR exploration game prototype for Lukut, Port Dickson (Negeri Sembilan). Spots: Lukut Fort & Museum, Lukut Riverside, Lukut Old Town (bird's nest) (single `index.html`, three.js).

- 3D map with avatar, landmark spots and wandering original creatures
- Walk into range → open camera (AR) → swipe to throw an orb and catch
- Catching a spot's guardian draws an A / B / C badge; collect all three to redeem a gift
- Real camera, GPS and gyroscope work when opened over https on a phone; otherwise it falls back to simulated walking
- Levels and XP, orb count, wild creatures that dodge and flee, sound and vibration
- Day / night map by local time, compass to the nearest spot, first-run tutorial, AR on/off toggle
- English by default, with a Chinese toggle (spot, creature and gift names are pairs in the config)
- Real-time shadows, gradient sky, windowed buildings that light up at night, flowing river, street lamps, outlined cartoon creatures
- Each spot replayable every 24 h; redeem gives a scannable QR voucher with expiry and a staff hold-to-confirm step

Edit `ANCHOR`, `SPOTS`, `CRE`, `GIFT`, `COOLDOWN_H` and `VOUCHER_DAYS` at the top of the script to change the district.
