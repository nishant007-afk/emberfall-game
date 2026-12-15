# Emberfall

Emberfall is a browser arena-survival game about a tiny flame in a forest full of shadows. Runs escalate as shadow swarms grow, starlight is harvested to level up and draft boons, and every run ends when the flame goes out.

## How to play

- Move with WASD, arrow keys, or by dragging. On touch screens, drag anywhere
  and use the dash button.
- Dash with Space or Shift (brief invulnerability). Press P to pause, F for
  fullscreen, M to mute.
- Your flames attack on their own. Positioning is your job.
- Collect starlight diamonds to level up, then draft one of three boons.
- The dark deepens every minute: more shadows, tougher hides, faster spawns.
- A boss called The Hungry Dark arrives every few minutes.
- Spent Stardust in the Armory buys permanent upgrades between runs.

## Co-op multiplayer

- Private rooms: the host clicks HOST, shares the 6 character code (click it to
  copy), then hits PLAY. Friends enter the code and click JOIN, or drop in
  mid-run.
- Public rooms: HOST PUBLIC claims a public slot, then PLAY. JOIN PUBLIC finds
  an open room instantly. No code needed.
- The host simulates the world and guests stream inputs and damage events.
  XP, drafts, and progression are shared as a team. Players who fall get
  back up next to a teammate after 5 seconds. The run ends when everyone
  is down at once.
- Multiplayer uses PeerJS over WebRTC, so players need an internet
  connection and the host tab must stay open.

## Run locally

Serve this folder with any static file server, for example:

    python -m http.server 8099

Then open http://localhost:8099 in your browser. Opening index.html directly
from disk also works for solo play.
