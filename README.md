# Sands of Dominion

**1.9.4 · Windows x64 · 2–8 players · Online and LAN · English / Română**

[Windows installer](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.4/SandsOfDominion-Setup.exe) · [Manual ZIP](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.4/Sands-of-Dominion-1.9.4-Win64.zip) · [Checksums](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.4/SHA256SUMS.txt) · [Public rooms](https://sands-of-dominion-halls.marcu-andrei89.chatgpt.site/)

**New in 1.9.4** — All 15 infantry variants have a new run cycle adapted from [Ajian Motion](https://github.com/Ajian-Motion/ajian-motion). Boots follow the ground and hands stay on the weapon as troops stop and fire. The match rules are unchanged from 1.9.2 and 1.9.3.

## Install or update

On a new PC, run **SandsOfDominion-Setup.exe** and choose a writable games folder. Keep at least 2 GiB free during installation. If Windows needs Microsoft Visual C++ x64, choose **Install Visual C++** in Setup and follow the Microsoft prompt. The game requires DirectX 12 and Shader Model 6. Keep your GPU driver current.

Already installed with Setup? Close the game and start it again from the usual shortcut. To use the optional model importer, run this installer once and choose the existing installation folder. For a manual installation, extract the complete ZIP into a new folder. The updater checks a signed manifest. The game and Setup executables are unsigned.

## Graphics on each PC

- **Settings → Screen resolution** changes the window or full-screen size. Borderless uses the desktop. Enter confirms. Esc or 15 seconds without confirmation restores the previous size.
- **Settings → Advanced graphics** controls the 3D render scale independently. A new profile selects DLSS Super Resolution on supported RTX cards or AMD FSR when available. The included FSR 4.1.2 runtime selects a supported version, including FSR 3 on fallback hardware. Check the active version after preview. Path tracing uses a separate filter.
- **F9** opens an optional community DLSS 5 preview. This requires DX12, SDR, compatible RTX hardware and a personal model. Setup never downloads it. If you have permission to use a trusted copy, choose **Graphics → Choose file** after installation and select **nvngx_dlssnr.dll**. The FP16 library is unsigned. The effect starts off every session. Try Eco at 35% and confirm with Enter. F10 compares it with DLSS SR.

## Play with friends

1. Open **Online rooms → Host a game**. Select **Invite only**, enter an access code and create the room. Share the 12-character ID and code privately.
2. Guests paste the ID with **Ctrl + V**, enter the access code and select **Ready**. The host starts the match. For local games use **Host LAN game** and **Join LAN game**.
3. Before leaving as host, open **Esc → Transfer hosting → Invite** and wait for confirmation. A sudden host shutdown ends the match.

## Română

Infanteria tuturor celor trei facțiuni are animații noi de alergare, oprire și tragere. Închide jocul și pornește-l din scurtătura existentă pentru actualizare. Pe un PC nou, folosește butonul **Windows installer** de mai sus. Alege **Settings → Language / Limbă → Română**. În **Setări → Rezoluția ecranului**, confirmă cu Enter sau revino cu Esc.

Pe Radeon alege **AMD FSR** în **Grafică avansată**. Pe RTX poți folosi **DLSS SR** direct. Pentru proba comunitară DLSS 5, importă un model personal compatibil din **Grafică** la finalul instalării și apasă **F9** în joc. Modelul nu este inclus. Setările sunt locale pentru fiecare jucător.

Tests used one RTX 3080 PC and separate clients through the public HTTPS relay and LAN loopback. Physical RTX 4090, Radeon RX 7000/9000 and connections between different homes remain unverified.
