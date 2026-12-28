# CENIT · Frontul salin

Un joc de strategie 3D în timp real pentru 2–8 comandanți, în română. Construiește o bază industrială, apără colectoarele de cristale și condu infanteria, blindatele și aviația pe șase hărți de deșert. Pe nisip, vibrațiile atrag un colos subteran.

**Versiunea 1.3.0 · Unreal Engine 5.9 · Multiplayer LAN**

Poți alege Aurelia, Bastion sau Vesper. Câștigi prin eliminare sau prin controlul releelor. Poți încerca o partidă și pe un singur calculator cu adversari AI.

## [Descarcă instalatorul pentru Windows x64 · 138 KiB](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.3.0/CENIT-Setup.exe)

Deschide **CENIT-Setup.exe**, alege dosarul și apasă **Descarcă și instalează**. Instalatorul descarcă aproximativ 549 MiB de pe GitHub și verifică arhiva și fișierele extrase. Poți întrerupe transferul și îl poți relua în același dosar. După instalare, partidele în rețeaua locală funcționează fără internet.

Păstrează cel puțin 1,5 GiB liberi pentru instalare. Jocul folosește DirectX 12 și Shader Model 6. Instalatorul folosește .NET Framework 4.8. Executabilele jocului și instalatorului sunt nesemnate digital.

## Ce s-a schimbat în 1.3.0

- La Cazarmă poți antrena **Năluca** și **Sabotorul**. M deplasează cercetașul în liniște. Trimite Sabotorul cu clic dreapta pe o clădire inamică. Proprietarul are 8 secunde să o salveze cu R și 320 de credite sau cu un inginer.
- Selectează un vehicul de elită și apasă **N**. Cu Prisma alegi direcția razei care străpunge țintele. Cu Titanul confirmi autodistrugerea prin clic pe el și ai 4 secunde să anulezi cu **X**. Cu Manta poți prelua un vehicul de luptă terestru timp de 12 secunde. Proprietarul îl poate recupera prin scanare.
- **Gheizerele** eliberează 5.600 de cristale sau 11.200 în modul bogat. Apasă **K**, trage în centrul gheizerului și ieși din cerc în 2,5 secunde. Cu refacerea activă, poți declanșa o nouă erupție după ce golești zona și trec două minute de la ultima erupție.
- **Terminalul** grupează comenzile timp de 4 secunde. Cu **N** trimiți nava mai devreme. Zborul durează 8 secunde. În **F3** poți opri focul asupra unui singur adversar. El poate încă trage.
- Deschide `Ghid.html` pentru filmul de 72 de secunde cu opt exemple. În joc, vezi F1 → Operațiuni și cele 40 de fișe din F2.

**Actualizare de la o versiune anterioară**

Descarcă noul instalator pe fiecare PC. Cel vechi rămâne legat de propria versiune. Alege dosarul părinte și păstrează vechiul joc separat. Verifică **v1.3.0** lângă „REȚEA LOCALĂ” pe toate calculatoarele. Protocolul LAN este acum 1030.

## Prima partidă

1. Instalați aceeași versiune pe toate calculatoarele din rețeaua locală. Alegeți nume de comandant diferite.
2. Gazda alege **Creează cameră LAN** și **Deschide camera**. Poate adăuga adversari AI apăsând pe locurile libere.
3. Ceilalți aleg **Intră într-o cameră**. Dacă lista rămâne goală, folosiți adresa IPv4 afișată de gazdă. Meciul folosește TCP 39240 și căutarea automată folosește UDP 39241.
4. Alegeți facțiunile și echipele. Participanții apasă **Sunt pregătit**, apoi gazda apasă **Începe partida**.

În joc, **F1** deschide ghidul și **F2** deschide arsenalul. Găsești și un ghid ilustrat în `Ghid.html`, lângă `Cenit.exe`.

## Instalare fără internet pe al doilea PC

Descarcă [arhiva completă pentru Windows](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.3.0/CENIT-1.3.0-LAN-Win64.zip), copiaz-o pe celălalt calculator, extrage tot dosarul și deschide **Cenit.exe**. Poți verifica ambele descărcări folosind [sumele SHA-256](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.3.0/SHA256SUMS.txt). Fișierele generate automat de GitHub sub numele „Source code” conțin pagina proiectului.
