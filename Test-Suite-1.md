
# Arkivering
Info om kolumnerna i tabellen nedan
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Typ: Typ av test t.ex. Negativ/Explorativ/Stresstestning
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes

| Id | Namn | Krav | Typ av test | Datum | Status |
|:--:|------|------|-------------|-------|--------|
| 1  |[Webbadress för arkivering via ett webbgränssnitt + Notifiering](#test-1)|[1.1, 4.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Behövs förbättras|
| 2  |[Komprimerad fil](#test-2)|[1.2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 3  |[Surfbar statisk kopia](#test-3)|[1.3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 4  |[Ange särskilda inställningar per arkivering](#test-4)|[1.4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Behövs förbättras|
| 5 |[Lista tidigare arkiveringar](#test-5)|[3.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 6  |[Förhandsgranska arkiveringar](#test-6)|[1.5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Behövs förbättras|
| 7  |[Kunna ange flera webbplatser för arkivering](#test-7)|[1.7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 8 |[Ladda ner tidigare arkiveringar](#test-8)|[1.6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 9  |[Radera tidigare arkiveringar](#test-9)|[1.8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 10 |Verifiering av äganderätt av webbplats[](#test-10)|[1.9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#kvalit%C3%A9tskrav)||||
| 11 |[Avancerad arkivering](#test-11)|||2018-05-14|Ok|
| 12 |[Ladda ner tidigare arkivering](#test-12)|||||
---
### Test #1
**Webbadress för arkivering via ett webbgränssnitt + Notifiering**   
Skapad: 2018-04-26  
Uppdaterad: 2018-05-14   
> Tidigare har arkiveringar gjorts manuellt av Meridium via ett vanligt datorprogram, med ett webbgränssnitt så ska Meridiums kunder själv kunna göra egna arkiveringar.

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Klicka på menyn _Arkivera_.
2. Konfirmera att fliken _Inställningar_ och inte _Avancerade inställningar_ är vald.
3. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
4. Lämna fälten _Subdomäner_ och _Sidor att exkludera_ tomma, resten av inställningarna kan vara de förinställda värdena.
5. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
6. Klicka på knappen _Arkivera och spara_.

### Förväntat resultat
* Sidan laddas om.
* En notifikation som indikerar att en arkivering är **startad**.
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.

---
### Test #2
**Komprimerad fil**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-07  
> Arkiveringsfilen blir nedladdningsbar via en länk som skickas via e-post samt via en länk i en lista på webbsidan. 

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. 1. Ladda ner filen genom att trycka på nedladdningslänken i den mottagna e-posten.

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

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
2. Resterande fält är till för att göra egna inställningar. Dokumentera vilka inställningar som görs och resultatet för eventuell felsökning.
3. Tryck på knappen _Arkivera och spara_.

### Förväntat resultat
* En notifikation som indikerar att en arkivering är **startad**.
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.

---

### Test #5
**Lista tidigare arkiveringar**  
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
**Kunna ange flera webbplatser för arkivering**  
Skapad: 2018-04-26  
Uppdaterad: 2018-05-07  
> Detta och schemaläggningsfunktionen bygger på att man kan spara sina inställningar per arkivering, på så vis kunna ha flera olika startpunkter för arkivering.

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
2. Lämna fälten _Subdomäner_ och _Sidor att exkludera_ tomma, resten av inställningarna kan vara de förinställda värdena.
3. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
4. Klicka på knappen _Spara_.

### Förväntat resultat
* En notifikation som indikerar att en arkivering är **sparad**.
* I menyn _Mina schemaläggningar_ listas dina sparade webbplatser.

---

### Test #8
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
### Test #9
**Radera tidigare arkiveringar**  
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
> I menyn _Mina arkiveringar_ listas innehåller användarens arkiveringar. Där ska man kunna förhandsgranska, ladda ner, och radera sina arkiveringar.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Klicka på menyn _Mina arkiveringar_, en lista över ens tidigare arkiveringar syns.
2. Välj en fil genom att klicka på det röda _X:et_.
3. Klicka på knappen _Radera_ i popuprutan.

### Förväntat resultat
* Popuprutan stängs ner och filen försvinner från listan.
* En notifikation om att filen är raderad visas.
* Ladda om sidan för att bekräfta att filen är raderad.

---
### Test #10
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
### Test #11
**Avancerad arkivering**  
Skapad: 2018-05-07  
Uppdaterad: 2018-05-10  
> Under fliken _Avancerade inställningar_ kan man skriva avancerade kommandon (s.k. "rådata") som skickas direkt till HTTrack. Senare är tanken att endast administratören ska kunna använda sig av rådata alternativet.

Exempel på kommandon:  
Vanligt kommando: `DIN_WEBBADRESS_HÄR -s0 -N0 -A100000000000 -%c10 -C0 -f2 -q`  
Förhandsgranska:  `DIN_WEBBADRESS_HÄR -* +*.html +*.css +*.js "+*.jpg*[<150]" "+*.png*[<150]"`  
Mer kommandon och en detaljerad beskrivning finns på [HTTrack User Guide](http://www.httrack.com/html/fcguide.html).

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

### Test #12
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
