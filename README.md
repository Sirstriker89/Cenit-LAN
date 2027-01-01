# Sands of Dominion

**1.9.1 · Windows x64 · 2–8 commanders online or on LAN · English / Română**

[Windows installer](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.1/SandsOfDominion-Setup.exe) · [Manual ZIP](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.1/Sands-of-Dominion-1.9.1-Win64.zip) · [Checksums](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.9.1/SHA256SUMS.txt) · [Public rooms](https://sands-of-dominion-halls.marcu-andrei89.chatgpt.site/)

## Play with friends

1. **Check the main menu for v1.9.1 on every PC.** If you installed 1.8.0 or 1.9.0 with Setup, close the game and use your existing shortcut to update. For a first install, run **SandsOfDominion-Setup.exe** once and choose a writable games folder with 2 GiB free.
2. Open **Online rooms → Host a game**. Select **Invite only**, enter an access code and create the room. Send your friends the 12-character ID and the code privately.
3. Guests open **Online rooms**, paste the invitation ID with **Ctrl + V**, enter the access code and join. Pick your factions and teams. Guests select **Ready** and the host starts the match.
4. To play on the same local network, select **Host LAN game** or **Join LAN game**. LAN uses TCP 39240 and UDP 39241. Online play uses an HTTPS relay.

A public lobby shows the host nickname, ID, map and available seats in the game and on the web. Invite-only rooms stay off that list.

## New in 1.9.1

- **Rotate before building.** R rotates 90°. Shift + R turns back. Ctrl + mouse wheel also works. A refinery needs a clear ramp. Outside placement, R still repairs.
- **Hand over a running match.** Before you leave, press Esc → Transfer hosting → Invite. Wait for the other player to accept and for the new host to be confirmed. Both players keep their armies. Closing the host before transfer ends the match.
- **Recover a connection.** With reconnect enabled, keep the game open for up to 90 seconds. AI defends your base without ordering new purchases while you reconnect.
- **Face three different AI plans.** Aurelia targets power, Bastion protects artillery and Vesper flanks. Aurelia now earns one credit per second per ten spare power, capped at ten.

## Instalare și joc în română

Pornește jocul din scurtătura instalatorului. Toți jucătorii trebuie să vadă **v1.9.1**. Limba se schimbă din **Settings → Language / Limbă → Română**. Pentru o partidă privată, gazda alege **Camere online → Pe invitație** și trimite prietenilor ID-ul și codul de acces. Vezi și ghidul ilustrat **Ghid.html**.

Apasă **R** la amplasare pentru a roti clădirea. Dacă găzduiești partida și vrei să pleci, apasă **Esc → Predă găzduirea → Invită**. Așteaptă confirmarea schimbării înainte să ieși.

## Installation details

Start **SandsOfDominion.exe** in the parent folder to keep automatic updates. A manual ZIP runs the extracted version directly. Setup checks a signed manifest and SHA-256 hashes. The Windows executables have no Authenticode signature.

Requires Windows x64, DirectX 12, Shader Model 6 and .NET Framework 4.8. The Visual C++ x64 installer is in Suport. Online QA used up to eight game instances through the live relay on a single PC. Results across different networks can vary.
