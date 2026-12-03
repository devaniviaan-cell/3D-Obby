# Blockbound — 3D Obby Race

A browser-based, Roblox-inspired blocky 3D obstacle course. Open `index.html` in a modern browser, or publish the repository with GitHub Pages.

## Play

- **WASD / arrow keys** to move, **Space** to jump, and **R** to return to your latest checkpoint.
- Drag the mouse to orbit the follow camera. Touch controls are available on small screens.
- Choose **Solo Run** or **Race Bots** from the start menu.
- For a friend race, one player hosts and shares the displayed room code; the other selects **Join With Code** and enters it.

## Friend-race note

Friend connections use PeerJS and its public signaling service, so both players need internet access and the PeerJS CDN must load. The game exchanges player positions directly between browsers; it does not include a dedicated server, matchmaking, accounts, or authoritative anti-cheat. Public PeerJS signaling availability and network/firewall settings can affect connections.

## Tech

The game is implemented in `index.html` and loads Three.js and PeerJS from public CDNs. No build step or package installation is required.
