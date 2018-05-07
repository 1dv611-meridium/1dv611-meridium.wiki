
# Arkivering
Info om kolumnerna i tabellen nedan
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Typ: Typ av test t.ex. Negativ/Explorativ/Stresstestning
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes
* Åtgärd: Om testet ej gick igenom så skall en Issue skapas och länkas in här

| Id | Namn | Krav | Typ av test | Datum | Status | Åtgärd |
|:--:|------|------|-------------|-------|--------|--------|
| 1  |[Ange en URL för arkivering via ett webbgränssnitt + Notifiering](#test-1)|[1.1, 4.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)|||||
| 2  |[Komprimerad fil](#test-2)|[1.2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)|||||
| 3  |[Surfbar statisk kopia](#test-3)|[1.3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)|||||
| 4  |[Ange särskilda inställningar per arkivering](#test-4)|[1.4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||||Issue [#2](https://github.com/1dv611-meridium/1dv611-meridium/issues/2) [#15](https://github.com/1dv611-meridium/1dv611-meridium/issues/15) [#30](https://github.com/1dv611-meridium/1dv611-meridium/issues/30)|
| 5  |[Förhandsgranska arkiveringar](#test-5)|[1.5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||||Issue [#6](https://github.com/1dv611-meridium/1dv611-meridium/issues/6)|
| 6  |[Kunna ange flera webbplatser för arkivering](#test-6)|[1.7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)|||||
| 7 |[Lista tidigare arkiveringar](#test-7)||||||
| 8  |[Ladda ner tidigare arkiveringar](#test-8)|[1.6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)|||||
| 9  |[Radera tidigare arkiveringar](#test-9)|[1.8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||||Issue [#6](https://github.com/1dv611-meridium/1dv611-meridium/issues/6)|
| 10  |Verifiering av äganderätt av webbplats[](#test-10)|[1.9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#kvalit%C3%A9tskrav)|||||

---
### Test #1
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
**Som användare av tjänsten kunna via ett webbgränssnitt ange en URL som ska arkiveras**  
**Som användare bli notifierad via email när en arkivering är färdig**
> Tidigare har arkiveringar gjorts manuellt av Meridium via ett vanligt datorprogram, med ett webbgränssnitt så ska Meridiums kunder själv kunna göra egna arkiveringar.

### Förkrav
1. [Användarhantering Test #1 - Registrering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-1)
2. [Användarhantering Test #2 - Inloggning](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-2)

### Instruktion
1. Ange en url till en webbplats som skall arkiveras i fältet _Huvuddomän att arkivera_.
2. Lämna fälten _Subdomän att arkivera_ och _Sidor att exkludera_ tomma, resten av inställningarna kan vara de förinställda värdena.
3. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
4. Klicka på knappen _Arkivera_.

### Förväntat resultat
* En notifikation som indikerar att en arkivering är **startad**.
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.
* Vid omladdning av webbsidan skall en ny fil visas i listan _Dina tidigare arkiveringar_.

---
### Test #2
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
**Arkiveringen resulterar i en komprimerad fil**
> Arkiveringsfilen blir nedladdningsbar via en länk som skickas via e-post samt via en länk i en lista på webbsidan. 

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Ladda ner filen genom att trycka på nedladdningslänken i den mottagna e-posten eller genom länken i listan _Dina tidigare arkiveringar_.
2. Bekräfta att det är en komprimerad fil.

### Förväntat resultat

---
### Test #3 
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
**Arkiveringen resulterar i surfbar statisk kopia av webbplatsen med tillhörande filer och bilder**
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
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
**Ange särskilda inställningar per arkivering**
> Subdomäner, sidor att exkludera, följa robots.txt, sidstruktur på den färdiga arkiveringen

### Förkrav
1. [Användarhantering Test #1 - Registrering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-1)
2. [Användarhantering Test #2 - Inloggning](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-2)

### Instruktion
1. Ange en url till en webbplats som skall arkiveras i fältet _Huvuddomän att arkivera_.
2. Resterande fält är till för att göra egna inställningar.

Som administratör skall man se filken _Avancerade inställningar_ där man kan skriva avancerade kommandon som skickas direkt till HTTrack.

### Förväntat resultat

---
### Test #5
Skapad: 2018-05-07  
Uppdaterad: 2018-05-07
**Kunna förhandsgranska en arkivering direkt i tjänsten**
> Kunna surfa in på en "lättare" variant av hemsidan som arkiverades i tjänsten utan att ladda ner något.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
1. Klicka på knappen _Mina arkiveringar_ i menyn.
2. Dina tidigare gjorda arkiveringar listas.
3. Klicka på knappen _förhandsgranska_.
4. En ny flik öppnas där den arkiverade sidan visas. 

### Förväntat resultat
* Vissa stora bilder kan saknas för att spara utrymme på servern.
* Externa CSS/JavaScript-filer saknas och därför kan sidan se lite annorlunda ut.
* Det skall gå att navigera via interna länkar, externa länkar går till den externa webbplatsen.

---
### Test #6
Skapad: 2018-04-26  
Uppdaterad: 2018-05-07 
**Kunna ange flera webbplatser som skall arkiveras**
> Detta och schemaläggningsfunktionen bygger på att man kan spara sina inställningar per arkivering, på så vis kunna ha flera olika startpunkter för arkivering.

### Förkrav
1. [Användarhantering Test #1 - Registrering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-1)
2. [Användarhantering Test #2 - Inloggning](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-2)

### Instruktion
1. Ange en url till en webbplats som skall arkiveras i fältet _Huvuddomän att arkivera_.
2. Lämna fälten _Subdomän att arkivera_ och _Sidor att exkludera_ tomma, resten av inställningarna kan vara de förinställda värdena.
3. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
4. Klicka på knappen _Spara_.

### Förväntat resultat
* En notifikation som indikerar att en arkivering är **sparad**.
* I menyn _Mina schemaläggningar_ listas dina sparade webbplatser.

---
### Test #7
Skapad: 2018-05-07
Uppdaterad: 2018-05-07 
**Lista tidigare arkiveringar**
> I listan _Dina tidigare arkiveringar_ innehåller användarens arkiveringar. Där ska man kunna förhandsgranska, ladda ner, och radera sina arkiveringar.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)
2. Ladda om sidan efter slutförd arkivering för att bekräfta att en arkivering är gjord, se om listan _Dina tidigare arkiveringar_ har filer.

### Instruktion
1. I listan _Dina tidigare arkiveringar_, klicka på ikonen X för att radera ett arkiv.
2. Klicka på knappen _Radera_ i popuprutan.

### Förväntat resultat
* Popuprutan stängs ner och filen försvinner från listan.
* Ladda om sidan för att bekräfta att filen är raderad.

---
### Test #8
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
**Ladda ner tidigare arkiveringar**
> Tidigare arkiveringar skall finnas tillgängliga att ladda ner genom en historik-del på hemsidan. 

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)

### Instruktion
På webbplatsens startsida (inloggad) finns det en lista över ens tidigare arkiveringar.
1. Klicka på en fil, nedladdning startar.
2. Packa upp filen på din dator och verifiera att det går att surfa på den statiska kopian. (vanligtvis är startvägen en fil som heter index.html)

### Förväntat resultat

---
### Test #9
Skapad: 2018-04-26  
Uppdaterad: 2018-04-26  
**Som användare av tjänsten kunna radera sina tidigare arkiveringar**
> I listan _Dina tidigare arkiveringar_ innehåller användarens arkiveringar. Där ska man kunna förhandsgranska, ladda ner, och radera sina arkiveringar.

### Förkrav
1. [Arkivering Test #1 - Arkivering](#test-1)
2. Ladda om sidan efter slutförd arkivering för att bekräfta att en arkivering är gjord, se om listan _Dina tidigare arkiveringar_ har filer.

### Instruktion
1. I listan _Dina tidigare arkiveringar_, klicka på ikonen X för att radera ett arkiv.
2. Klicka på knappen _Radera_ i popuprutan.

### Förväntat resultat
* Popuprutan stängs ner och filen försvinner från listan.
* Ladda om sidan för att bekräfta att filen är raderad.

---
### Test #10
Skapad: 2018-05-07
Uppdaterad: 2018-05-07  
**Verifiering av äganderätt av webbplats**
> För säkerhet skall man kunna visa att man "äger" webbplatsen man vill arkivera. Detta görs genom en fil som läggs i webbplatsens

### Förkrav
1. 

### Instruktion
1. 

### Förväntat resultat
* 

---


