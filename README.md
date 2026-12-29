# CENIT · Frontul salin

Un joc de strategie 3D în timp real pentru 2–8 comandanți, în română. Construiește o bază industrială, apără colectoarele de cristale și condu infanteria, blindatele și aviația pe șase hărți de deșert. Pe nisip, vibrațiile atrag un colos subteran.

**Versiunea 1.4.0 · Unreal Engine 5.9 · Multiplayer LAN**

Poți alege Aurelia, Bastion sau Vesper. Câștigi prin eliminare sau prin controlul releelor. Poți încerca o partidă și pe un singur calculator cu adversari AI.

## [Descarcă instalatorul pentru Windows x64 · 138 KiB](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.4.0/CENIT-Setup.exe)

Deschide **CENIT-Setup.exe**, alege dosarul și apasă **Descarcă și instalează**. Instalatorul descarcă aproximativ 621 MiB de pe GitHub și verifică arhiva și fișierele extrase. Poți întrerupe transferul și îl poți relua în același dosar. După instalare, partidele în rețeaua locală funcționează fără internet.

Păstrează cel puțin 1,6 GiB liberi pentru instalare. Jocul folosește DirectX 12 și Shader Model 6. Instalatorul folosește .NET Framework 4.8. Executabilele jocului și instalatorului sunt nesemnate digital.

## Furtunile deșertului · 1.4.0

Din **Camera de joc → Reguli**, gazda poate alege **Clasic**, toate cele șapte opțiuni sau o combinație personalizată. Verificați setările și confirmați din nou după modificări.

- Furtunile bruiază radarele locale, încetinesc zborul și scad vizibilitatea. Urmărește banda de pe minimapă. Noaptea, menține proiectoarele și radarele alimentate.
- Cu un **inginer**, clic dreapta pe epavă recuperează piese. Cu **N și clic stânga** refaci vehiculul. Trimite un inginer la un avanpost abandonat ca să îl preiei.
- Atacă stâncile fisurate pentru a deschide drumuri. Trupele avansează în grad la 2, 5 și 9 eliminări.
- Cu reconectarea activă, ține jocul deschis dacă pierzi legătura. AI-ul apără baza, iar clientul încearcă să revină automat timp de 90 de secunde. Ieșirea voluntară e definitivă. Partida depinde de gazdă.
- Deschide **Ghid.html** pentru filmul cu opt capitole sau apasă **F1 → Furtuni** în meci.

**Actualizare de la o versiune anterioară**

Descarcă instalatorul nou pe fiecare PC. Cel vechi rămâne legat de propria versiune. Alege dosarul părinte și păstrează vechiul joc separat. Verifică **v1.4.0** lângă „REȚEA LOCALĂ” pe toate calculatoarele. Protocolul LAN este 1040.

## Prima partidă

1. Instalați aceeași versiune pe toate calculatoarele din rețeaua locală. Alegeți nume de comandant diferite.
2. Gazda alege **Creează cameră LAN** și **Deschide camera**. Poate adăuga adversari AI apăsând pe locurile libere.
3. Ceilalți aleg **Intră într-o cameră**. Dacă lista rămâne goală, folosiți adresa IPv4 afișată de gazdă. Meciul folosește TCP 39240 și căutarea automată folosește UDP 39241.
4. Alegeți facțiunile și echipele. Participanții apasă **Sunt pregătit**, apoi gazda apasă **Începe partida**.

În joc, **F1** deschide ghidul și **F2** deschide arsenalul. Găsești și un ghid ilustrat în `Ghid.html`, lângă `Cenit.exe`.

## Instalare fără internet pe al doilea PC

Descarcă [arhiva completă pentru Windows](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.4.0/CENIT-1.4.0-LAN-Win64.zip), copiaz-o pe celălalt calculator, extrage tot dosarul și deschide **Cenit.exe**. Poți verifica ambele descărcări folosind [sumele SHA-256](https://github.com/Sirstriker89/Cenit-LAN/releases/download/v1.4.0/SHA256SUMS.txt). Fișierele generate automat de GitHub sub numele „Source code” conțin pagina proiectului.
