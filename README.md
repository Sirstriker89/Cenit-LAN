# CENIT · Frontul salin

Un joc de strategie 3D în timp real pentru 2–8 comandanți, în română. Construiește o bază industrială, apără colectoarele de cristale și condu infanteria, blindatele și aviația pe șase hărți de deșert. Pe nisip, vibrațiile atrag un colos subteran.

**Versiunea 1.2.0 · Unreal Engine 5.9 · Multiplayer LAN**

Poți alege Aurelia, Bastion sau Vesper. Câștigi prin eliminare sau prin controlul releelor. Poți încerca o partidă și pe un singur calculator cu adversari AI.

## [Descarcă instalatorul pentru Windows x64 · 138 KiB](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.2.0/CENIT-Setup.exe)

Deschide **CENIT-Setup.exe**, alege dosarul și apasă **Descarcă și instalează**. Instalatorul descarcă aproximativ 461 MiB de pe GitHub și verifică arhiva și fișierele extrase. Poți întrerupe transferul și îl poți relua în același dosar. După instalare, partidele în rețeaua locală funcționează fără internet.

Păstrează cel puțin 1,3 GiB liberi pentru instalare. Jocul folosește DirectX 12 și Shader Model 6. Instalatorul folosește .NET Framework 4.8. Executabilele jocului și instalatorului sunt nesemnate digital.

## Ce s-a schimbat în 1.2.0

- **Cristale** · Fiecare bază are un filon de 24.500 de cristale. Se refac până la 2.450 pe minut pe filon. „Zăcăminte bogate” dublează ambele cantități. „Refacere cristale” e activată implicit. Gazda o poate opri în camera LAN. Ține cursorul peste cristale pentru a vedea rezerva și timpul rămas. Colectoarele care așteaptă resurse pornesc singure la loc. Vezi filmul din Ghid.html.
- **Logistică** · Albatros transportă automat colectoarele pe drumurile lungi. La Terminal, prețurile și stocul se schimbă în fiecare minut.
- **Protecția bazei** · Pune beton sub clădiri și folosește un rezonator pentru a atrage colosul departe de colectoare. Zidurile opresc acum focul direct.
- **Comenzi** · Y schimbă formația, U ordonă retragerea, K țintește terenul, iar O pornește șarja cu un Mastodont sau Titan.
- **Alianțe** · Deschide F3 în timpul meciului. Toți comandanții umani activi din cele două tabere trebuie să accepte unirea.
- **Facțiuni** · Radarul deblochează Arc solar, Redută sau Jet de vale la nivelul II. AI poate folosi tehnologia avansată. Unitățile așteaptă o ieșire liberă dacă fabrica este înconjurată.

**Actualizare de la 1.0.x sau 1.1.0**

Descarcă din nou instalatorul de pe această pagină. Fiecare instalator descarcă versiunea lui. Alege dosarul părinte, iar instalatorul va adăuga subdosarul `CENIT-1.2.0`. Poți păstra jocul vechi. Actualizează toate calculatoarele din meci. Protocolul LAN s-a schimbat. Verifică numărul **v1.2.0** lângă „REȚEA LOCALĂ” în meniu.

## Prima partidă

1. Instalați aceeași versiune pe toate calculatoarele din rețeaua locală. Alegeți nume de comandant diferite.
2. Gazda alege **Creează cameră LAN** și **Deschide camera**. Poate adăuga adversari AI apăsând pe locurile libere.
3. Ceilalți aleg **Intră într-o cameră**. Dacă lista rămâne goală, folosiți adresa IPv4 afișată de gazdă. Meciul folosește TCP 39240 și căutarea automată folosește UDP 39241.
4. Alegeți facțiunile și echipele. Participanții apasă **Sunt pregătit**, apoi gazda apasă **Începe partida**.

În joc, **F1** deschide ghidul și **F2** deschide arsenalul. Găsești și un ghid ilustrat în `Ghid.html`, lângă `Cenit.exe`.

## Instalare fără internet pe al doilea PC

Descarcă [arhiva completă pentru Windows](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.2.0/CENIT-1.2.0-LAN-Win64.zip), copiaz-o pe celălalt calculator, extrage tot dosarul și deschide **Cenit.exe**. Poți verifica ambele descărcări folosind [sumele SHA-256](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.2.0/SHA256SUMS.txt). Fișierele generate automat de GitHub sub numele „Source code” conțin pagina proiectului.
