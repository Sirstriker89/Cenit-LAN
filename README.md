# Sands of Dominion

**1.9.2 · Windows x64 · 2–8 commanders online or on LAN · English / Română**

[Windows installer](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.2/SandsOfDominion-Setup.exe) · [Manual ZIP](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.2/Sands-of-Dominion-1.9.2-Win64.zip) · [Checksums](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.2/SHA256SUMS.txt) · [Public rooms](https://sands-of-dominion-halls.marcu-andrei89.chatgpt.site/)

**Everyone needs v1.9.2.** Close the game and use your existing Setup shortcut. For a first installation, run **SandsOfDominion-Setup.exe** once. Choose a writable games folder. Setup needs 1.9 GiB of free space during a fresh installation. For a manual installation, extract the complete ZIP to a new folder.

## Play with friends

1. Open **Online rooms → Host a game**. Select **Invite only**, enter an access code and create the room. Share the 12-character ID and code privately.
2. Guests open **Online rooms**, paste the invitation ID with **Ctrl + V**, enter the access code and join. Pick factions and teams. Guests select **Ready** and the host starts the match.
3. For a local match use **Host LAN game** or **Join LAN game**. LAN uses TCP 39240 and UDP 39241. Online play uses the HTTPS relay.
4. To leave as host, open **Esc → Transfer hosting → Invite**. Wait for confirmation before exiting. An unexpected host shutdown ends the match.

## Graphics and harvesters

- **Screen resolution** is in Settings. Choose full screen, borderless or windowed, independently of the 3D render scale. Borderless uses the desktop size. Press Enter to keep your choice. Esc or 15 seconds without confirmation restores the previous mode.
- **Albatross** transports harvesters on long or blocked routes, including across impassable ridges. A vehicle waiting for an aircraft gets priority over time. Short, clear trips stay on the ground. Select the aircraft to see the destination and load. G parks it, X resumes.
- **F9** opens the optional community DLSS 5 preview. Try Eco at 35% first. After confirmation, F10 toggles a comparison with DLSS Super Resolution. Each player chooses their own graphics options.

The community effect starts off each session and requires DirectX 12, SDR, compatible GeForce RTX hardware and a separately verified local library. No neural rendering model is included or downloaded. The FP16 compatibility library is unsigned executable code. See **Ghid.html** for details and **NOTICES.txt** for NVIDIA SDK terms. NVIDIA DLSS Super Resolution is a separate option on compatible GPUs. Use TSR on supported AMD or Intel cards.

### Română

Toți jucătorii au nevoie de 1.9.2. Dacă ai instalat jocul cu Setup, închide-l și deschide-l din scurtătura existentă. Alege **Settings → Language / Limbă → Română**. În **Setări → Rezoluția ecranului**, confirmă cu Enter sau revino cu Esc. **F9** deschide proba comunitară DLSS 5 dacă ai un model local compatibil. Jocul nu îl descarcă. Pentru transport, selectează colectorul și dă clic dreapta pe un filon. Albatrosul preia automat drumurile lungi sau blocate. G îl parchează, X reia zborurile.

Online tests used separate Windows processes on one PC with the public HTTPS relay. Connections between different homes remain unverified. The updater verifies a signed manifest. The Windows executables are unsigned.
