# Iron RTS: battle sandbox and network test (v0.04, test build)

**Play:** https://hhs-comits.github.io/ironblood.play/iron-rts/
(if that one does not start: https://hhs-comits.github.io/ironblood.play/iron-rts/nothreads/)

A test of Iron RTS: four armies of spearmen, hunters and outriders. Chrome, Edge or Firefox on a PC
with a graphics card. Press **F1** in the game for the keys.

**Network match (new in v0.04):** PC and browser players can play each other.
- One player picks "Host with a join code" and reads out the code (it looks like WOLF-4821).
- The others type it next to "Join". Up to four players, each picks a side in the lobby.
- On the same local network, PCs can also use "Host on this network" and join with the host's address.
- Orders run 0.2 s after the click on every computer. The game checks that every computer still has the
  same battle and shows "OUT OF SYNC" if not.

**Alone:** "Battle sandbox". Left-drag selects your units, right-click moves or attacks, R then a click
attack-moves, T stops. F5 sends every army to the middle, F6 plays the next side. F2 saves, F3 loads,
F4 replays the battle from the start, F10 goes back to the menu. F8 / F9 run the benchmark with 4000 /
10,000 units (also `?bench=4000` or `?bench=10000` in the address bar).

The first visit may reload the page once (it needs that to run with threads).

Windows version: `iron-rts-windows-v0.04.zip` (unzip and keep `iron-rts.exe` next to both `.dll` files).
