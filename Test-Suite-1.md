# Arkivering
Info om kolumnerna i tabellen nedan
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Typ: Typ av test t.ex. Negativ/Explorativ/Stresstestning
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes

|   Id  | Namn                                                                      | Krav                                                                                                         | Typ av test | Datum      | Status             |
|:-----:|---------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-------------|------------|--------------------|
|   1   | [Webbadress för arkivering via ett webbgränssnitt + Notifiering](#test-1) | [1.1, 1.7, 4.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) |             | 2018-05-16 | Godkänd            |
|   2   | [Komprimerad fil](#test-2)                                                | [1.2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)           |             | 2018-05-16 | Godkänd            |
|   3   | [Surfbar statisk kopia](#test-3)                                          | [1.3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)           |             | 2018-05-16 | Godkänd            |
|   4   | [Ange särskilda inställningar per arkivering](#test-4)                    | [1.4, 1.7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)      |             | 2018-05-16 | Behöver förbättras |
|   5   | [Lista sparade arkiveringar](#test-5)                                     | [1.7, 3.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)      |             | 2018-05-16 | Godkänd            |
|   6   | [Förhandsgranska arkiveringar](#test-6)                                   | [1.5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)           |             | 2018-05-16 | Behöver förbättras |
|   7   | [Ladda ner tidigare arkiveringar](#test-7)                                | [1.6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)           |             | 2018-05-16 | Godkänd            |
|   8   | [Ändra inställningar på en sparad arkivering](#test-8)                    |                                                                                                              |             |            |                    |
|   9   | [Kör en tidigare arkivering](#test-9)                                     |                                                                                                              |             |            |                    |
|   10  | [Radera tidigare specifik arkivering](#test-10)                           | [1.8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)           |             | 2018-05-14 | Godkänd            |
|   11  | Verifiering av äganderätt av webbplats[](#test-11)                        | [1.9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#kvalit%C3%A9tskrav)          |             |            |                    |
|   12  | [Avancerad arkivering](#test-12)                                          |                                                                                                              |             | 2018-05-14 | Godkänd            |
|   13  | [Ladda ner tidigare arkivering](#test-13)                                 |                                                                                                              |             |            |                    |
---
### Test #1
**Webbadress för arkivering via ett webbgränssnitt + Notifiering**   
Skapad: 2018-04-26  
Uppdaterad: 2018-05-14   
> Tidigare har arkiveringar gjorts manuellt av Meridium via ett vanligt datorprogram, med ett webbgränssnitt så ska Meridiums kunder själv kunna göra egna arkiveringar.

### Postman
Test 1.1 Create an archive with no settings

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Klicka på menyn _Arkivera_.
2. Bekräfta att fliken _Inställningar_ och inte _Avancerade inställningar_ är vald.
3. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
4. Lämna fälten _Subdomäner_ och _Sidor att exkludera_ tomma, resten av de _extra inställningarna_ kan vara de förinställda värdena.
5. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
6. Klicka på knappen _Arkivera_.

### Förväntat resultat
* Sidan laddas om.
* En notifikation som indikerar att en arkivering är **startad**.
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.
* Klicka på menyn _Mina arkiveringar_, bekräfta att en ny rad visas med kolumnen _Senast uppdaterad_ var bara för några sekunder sedan.

---

### Test #2
**Komprimerad fil**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-07  
> Arkiveringsfilen blir nedladdningsbar via en länk som skickas via e-post samt via en länk i en lista på webbsidan. 

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Ladda ner filen genom att trycka på nedladdningslänken i den mottagna e-posten.

### Förväntat resultat
* Nedladdning av en komprimerad fil startas.
---
### Test #3 
**Surfbar statisk kopia**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-07  
> Nedladdad zip-fil skall innehålla en vald hemsidas struktur och vara "surfbar", dvs alla lokala länkar, bilder och filer skall kunna nås i "offline-läge".

### Förkrav
1. [Arkivering Test #2 - Arkiveringen resulterar i en komprimerad fil](#test-2)

### Instruktion
1. Packa upp filen till en ny mapp.
2. Öppna mappen och klicka på startsidan (oftast index.html)

### Förväntat resultat
* Alla lokala länkar skall fungera lokalt (se adressfältet).
* Bilder skall visas som på orginalsidan.
* Eventuella filer skall gå att laddas ner.
* Externa länkar skall gå till externa webbsidor (se adressfältet).

---
### Test #4
**Ange särskilda inställningar per arkivering**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-14  
> Subdomäner, sidor att exkludera, följa robots.txt, sidstruktur på den färdiga arkiveringen

### Postman
Test 1.2 - 2.17 

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
2. Resterande fält är till för att göra egna inställningar. Dokumentera vilka inställningar som görs och resultatet för eventuell felsökning.
3. Tryck på knappen _Arkivera_.

### Förväntat resultat
* En notifikation som indikerar att en arkivering är **startad**.
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.
* Klicka på menyn _Mina arkiveringar_, bekräfta att en ny rad visas med kolumnen _Senast uppdaterad_ var bara för några sekunder sedan.

---

### Test #5
**Lista sparade arkiveringar**  
Skapad: 2018-05-07  
Uppdaterad: 2018-05-14  
> I menyn _Mina arkiveringar_ listas användarens arkiveringar. Där ska man kunna uppdatera, förhandsgranska, ladda ner och radera sina arkiveringar.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Klicka på menyn _Mina arkiveringar_.
2. Tidigare arkiveringar listas i tabellen _Mina arkiveringar_.
3. Klicka på raden för den arkiveringen du gjorde senast.
4. I tabellen _Tidigare arkiveringar_ listas tidigare gjorda arkiveringar gjorda under denna sparade arkivering.

### Förväntat resultat
* Den senast gjorda arkiveringen (med eventuellt tidigare gjorda arkiveringar) listas.

---

### Test #6
**Förhandsgranska arkiveringar**  
Skapad: 2018-05-07  
Uppdaterad: 2018-05-14  
> Kunna surfa in på en "lättare" variant av hemsidan som arkiverades i tjänsten utan att ladda ner något.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Klicka på menyn _Mina arkiveringar_.
2. Tidigare arkiveringar listas i tabellen _Mina arkiveringar_.
3. Klicka på raden för den arkiveringen du gjorde senast.
4. I tabellen _Tidigare arkiveringar_ listas tidigare gjorda arkiveringar gjorda under denna sparade arkivering.
3. Klicka på knappen _Förhandsgranska_.
4. En ny flik öppnas där den arkiverade sidan visas. 

### Förväntat resultat
* Stora bilder kan saknas för att spara utrymme på servern.
* Eventuella nedladdningsbara filer finns ej med.
* Externa CSS/JavaScript-filer saknas och därför kan sidan se lite annorlunda ut.
* Det skall gå att navigera via lokala länkar (se adressfältet).
* Externa länkar går till den externa webbplatsen (se adressfältet).
* Alla lokala länkar skall fungera lokalt (se adressfältet).

---

### Test #7
**Ladda ner tidigare arkiveringar**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-07  
> I menyn _Mina arkiveringar_ listas innehåller användarens arkiveringar. Där ska man kunna förhandsgranska, ladda ner, och radera sina arkiveringar.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Klicka på menyn _Mina arkiveringar_, en lista över ens tidigare arkiveringar syns.
2. Välj en fil genom att klicka på knappen _ladda ner_, nedladdning startar.
3. Packa upp filen på din dator och verifiera att det går att surfa på den statiska kopian. (vanligtvis är startvägen en fil som heter index.html)

### Förväntat resultat
* Alla lokala länkar skall fungera lokalt (se adressfältet).
* Bilder skall visas som på orginalsidan.
* Eventuella filer skall gå att laddas ner.
* Externa länkar skall gå till externa webbsidor (se adressfältet).

---

### Test #8
**Ändra inställningar på en sparad arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18  

### Förkrav
1. [Arkivering Test #5 - Lista sparade arkiveringar](#Test-5)

### Instruktion
1. Klicka på raden högst upp i tabellen _Mina arkiveringar_.
2. En ny sida laddas. 
3. Bekräfta att knapparna _Arkivera nu_ och _Radera_ syns. Knappen _Pausa_ skall inte synas.
4. Bekräfta att rätt inställningar syns i formuläret samt att inga tidigare arkiveringar syns i tabellen _Tidigare arkiveringar_.
5. Bekräfta att den nya kryssrutan _Skicka notifikationer_ är ikryssad.
6. Ändra valfri inställning och tryck på _Spara_.

### Förväntat resultat
- Sidan laddas om.
- En notifikation som indikerar att en arkivering är **uppdaterad**.
- Bekräfta att ändringen du gjorde fortfarande syns.
- Klicka på menyn _Mina arkiveringar_.
- Bekräfta att kolumnen _Senast uppdaterad_ har nollställts på raden högst upp i tabellen _Mina arkiveringar_.

---

### Test #9
**Kör en tidigare arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18  
> Utöver att en arkivering automatiskt körs vid den schemalagda tiden så kan man när som helst starta den manuellt.

### Förkrav
1. [Arkivering Test #5 - Lista sparade arkiveringar](#Test-5)

### Instruktion
1. Klicka på en rad i tabellen _Mina arkiveringar_.
2. En ny sida laddas. 
3. Klicka på knappen _Arkivera nu_.

### Förväntat resultat
- Sidan laddas om.
- En notifikation som indikerar att en arkivering är **startad**.
- Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.
- När en e-post har mottagits: Ladda om sidan och bekräfta att en ny rad i listan _Tidigare arkiveringar_ har tillkommit.

---

### Test #10
**Radera tidigare specifika arkiveringar**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-18  
> I menyn _Mina arkiveringar_ listas innehåller användarens sparade arkiveringar. Därifrån kan man klicka sig in på en specifik sparad arkiveringsinställning för att kunna göra ändringar i inställningen samt kunna förhandsgranska, ladda ner, och radera tidigare arkiveringar gjorde med den specifika inställningen.

### Förkrav
1. [Arkivering Test #5 - Lista sparade arkiveringar](#Test-5)

### Instruktion
1. I listan _Tidigare arkiveringar_ visas tidigare arkiveringar gjorda med den valda inställningen.
2. Radera en fil genom att klicka på det röda _X:et_.
3. Klicka på knappen _Radera_ i popuprutan.

### Förväntat resultat
* Popuprutan stängs ner och filen försvinner från listan.
* En notifikation som indikerar att  filen är **raderad**.
* Ladda om sidan för att bekräfta att filen är raderad.

---
### Test #11
**Verifiering av äganderätt av webbplats**  
Skapad: 2018-05-07  
Uppdaterad: 2018-05-07  
> För säkerhet skall man kunna visa att man "äger" webbplatsen man vill arkivera. Detta görs genom en fil som läggs i webbplatsens

### Förkrav
1. 

### Instruktion
1. 

### Förväntat resultat
* 

---
### Test #12
**Avancerad arkivering**  
Skapad: 2018-05-07  
Uppdaterad: 2018-05-10  
> Under fliken _Avancerade inställningar_ kan man skriva avancerade kommandon (s.k. "rådata") som skickas direkt till HTTrack. Senare är tanken att endast administratören ska kunna använda sig av rådata alternativet.

Exempel på kommandon:  
Vanligt kommando: `DIN_WEBBADRESS_HÄR -s0 -N0 -A100000000000 -%c10 -C0 -f2 -q`  
Förhandsgranska:  `DIN_WEBBADRESS_HÄR -* +*.html +*.css +*.js "+*.jpg*[<150]" "+*.png*[<150]"`  
Mer kommandon och en detaljerad beskrivning finns på [HTTrack User Guide](http://www.httrack.com/html/fcguide.html).

### Postman
Test 3 Create an advanced archive

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Klicka på menyn _Arkivera_.
2.  Välj fliken  _Avancerade inställningar_.
3. Skriv in ditt kommando.
4. Lämna inställningen _Schemaläggning_ på standardvärdet _Ingen schemaläggning_.
5. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
6. Klicka på knappen _Arkivera_.

### Förväntat resultat
* Sidan laddas om.
* En notifikation som indikerar att en arkivering är **startad**.
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.

---

### Test #13
**Ladda ner tidigare arkivering**  
Skapad: 2018-05-14   
Uppdaterad: 2018-05-14  

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Klicka på menyn _Mina arkiveringar_.
2. Tidigare arkiveringar listas i tabellen _Mina arkiveringar_.
3. Klicka på raden för den arkiveringen du gjorde senast.
4. I tabellen _Tidigare arkiveringar_ listas tidigare gjorda arkiveringar gjorda under denna sparade arkivering.
5. Tryck på knappen _Ladda ner_.

### Förväntat resultat
* Nedladdning av en komprimerad fil startas.

---
