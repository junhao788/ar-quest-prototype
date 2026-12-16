# 探区寻宝 AR · prototype

Location-based mobile AR exploration game prototype (single `index.html`, three.js).

- 3D map with avatar, landmark spots and wandering original creatures
- Walk into range → open camera (AR) → swipe to throw an orb and catch
- Catching a spot's guardian draws an A / B / C badge; collect all three to redeem a gift
- Real camera, GPS and gyroscope work when opened over https on a phone; otherwise it falls back to simulated walking

Edit `ANCHOR`, `SPOTS`, `CRE` and `GIFT` at the top of the script to change the district.
