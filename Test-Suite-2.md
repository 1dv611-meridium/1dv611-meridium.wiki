
# Schemaläggning
Info om kolumnerna i tabellen nedan
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Typ: Typ av test t.ex. Negativ/Explorativ/Stresstestning
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes

| Id | Namn | Krav | Typ av test | Datum | Status | 
|:--:|------|------|-------------|-------|--------|
| 1  |[Schemalägg en arkivering](#test-1)|[2.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 2  |[Schemalägg en avancerad arkivering](#test-2)|[2.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 3  |[Lista sparade schemaläggningar](#test-3)|[3.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|
| 4  |[Ändra inställningar på en sparad schemaläggning](#test-4)|||2018-05-14|Ok|
| 5  |[Kör en schemaläggning](#test-5)|||2018-05-14|Ok|
| 6  |[Pausa en schemaläggning](#test-6)|||2018-05-14|Ok|
| 7  |[Starta en schemaläggning](#test-7)|||2018-05-14|Ok|
| 8  |[Radera sparade schemaläggningar](#test-8)|||2018-05-14|Ok|
| 9  |[Lista arkiveringshistorik per schemaläggning](#test-9)|[3.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav)||2018-05-14|Ok|

---
### Test #1 
**Schemalägg en arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-14  
> Användaren ska kunna schemalägga hur ofta arkiveringen av den valda webbplatsen ska ske.

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1.  Klicka på menyn _Arkivera_.
2. Konfirmera att fliken _Inställningar_ och inte _Avancerade inställningar_ är vald.
3. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
4. Lämna fälten _Subdomäner_ och _Sidor att exkludera_ tomma. Inställningarna _Följ webbplatsens regler_ och _Mappstruktur_ kan vara de förinställda värdena.
5. Välj ett alternativ på inställningen _Schemaläggning_
6. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
7. Klicka på knappen _Arkivera_.

### Förväntat resultat
- Sidan laddas om.
- En notifikation som indikerar att en arkivering är **sparad**.
- Klicka på menyn _Mina arkiveringar_, bekräfta att en ny rad visas med kolumnen _Senast uppdaterad_ var bara för några sekunder sedan.
- Bekräfta att kolumnen _Schemalagd_ visar det val du gjorde.

---

### Test #2  
**Schemalägg en avancerad arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-14  
> Användaren ska kunna schemalägga hur ofta arkiveringen av den valda webbplatsen ska ske.  
> Under fliken _Avancerade inställningar_ kan man skriva avancerade kommandon (s.k. "rådata") som skickas direkt till HTTrack. Senare är tanken att endast administratören ska kunna använda sig av rådata alternativet.

Exempel på kommandon:  
Vanligt kommando: `DIN_WEBBADRESS_HÄR -s0 -N0 -A100000000000 -%c10 -C0 -f2 -q`  
Förhandsgranska: `DIN_WEBBADRESS_HÄR -* +*.html +*.css +*.js "+*.jpg*[<150]" "+*.png*[<150]"`  
Mer kommandon och en detaljerad beskrivning finns på [HTTrack User Guide](http://www.httrack.com/html/fcguide.html).

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Klicka på menyn _Arkivera_.
2. Välj fliken _Avancerade inställningar_.
3. Skriv in ditt kommando.
4. Välj ett alternativ på inställningen _Schemaläggning_.
5. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
6. Klicka på knappen _Arkivera_.

### Förväntat resultat
- Sidan laddas om.
- En notifikation som indikerar att en arkivering är **sparad**.
- Klicka på menyn _Mina arkiveringar_, bekräfta att en ny rad visas med kolumnen _Senast uppdaterad_ var bara för några sekunder sedan.
- Bekräfta att kolumnen _Schemalagd_ visar den val du gjorde.

---

### Test #3
**Lista sparade schemaläggningar**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  
> För att kunna hantera och ändra inställningar på en schemaläggning behövs tidigare schemaläggningar sparas och kunna listas.

### Förkrav
1. [Schemaläggning Test #1 - Schemalägg en arkivering](#Test-1)

### Instruktion
1. Klicka på menyn _Mina schemaläggningar_.
2. Bekräfta att minst 2 rader visas (från [test #1 (schemalägg en arkivering)](#Test-1) och [ test #2 (schemalägg en avancerad arkivering)](#Test-2)) och sorterade efter senast tillagd. (OBS: Ej efter kolumnen _Senast uppdaterad_)

### Förväntat resultat
- Minst 2 rader syns.

---

### Test #4
**Ändra inställningar på en sparad schemaläggning**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  

### Förkrav
1. [Schemaläggning Test #2 - Lista sparade schemaläggningar](#Test-2)

### Instruktion
1. Klicka på en rad i tabellen _Mina schemalagda arkiveringar_.
2. En ny sida laddas. 
3. Bekräfta att _Arkivera nu_, _Pausa_ och _Radera_ knapparna syns.
4. Bekräfta att rätt inställningar syns i formuläret samt att inga tidigare arkiveringar syns i tabellen _Mina tidigare arkiveringar_.
5. Bekräfta att den nya kryssrutan _Skicka notifikationer_ är ikryssad.
6. Ändra valfri inställning och tryck på _Spara_.

### Förväntat resultat
- Du blir skickad tillbaka till tabellen _Mina schemalagda arkiveringar_.
- Kolumnen _Senast uppdaterad_ har nollställts.
- En notifikation som indikerar att en schemaläggning är **uppdaterad**.
- Klicka på samma rad i tabellen och bekräfta att ändringen är gjord i formuläret som visas på nya sidan.

---

### Test #5
**Kör en schemaläggning**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  
> Utöver att en arkivering automatiskt körs vid den schemalagda tiden så kan man när som helst starta den manuellt.

### Förkrav
1. [Schemaläggning Test #2 - Lista sparade schemaläggningar](#Test-2)

### Instruktion
1. Klicka på en rad i tabellen _Mina schemalagda arkiveringar_.
2. En ny sida laddas. 
3. Klicka på knappen _Arkivera nu_.

### Förväntat resultat
- Sidan laddas om.
- En notifikation som indikerar att en arkivering är **startad**.
- Klicka på samma rad i tabellen och bekräfta att ändringen är gjord i formuläret som visas på nya sidan.
- Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats med en fungerande nedladdningslänk.
- När en e-post har mottagits: Ladda om sidan och bekräfta att en ny rad i listan _Mina tidigare arkiveringar_ har tillkommit.
---

### Test #6
**Pausa en schemaläggning**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  
> En pausad schemaläggning kommer inte köras vid schemaläggningstillfället.

### Förkrav
1. [Schemaläggning Test #2 - Lista sparade schemaläggningar](#Test-2)

### Instruktion
1. Klicka på en rad i tabellen _Mina schemalagda arkiveringar_.
2. En ny sida laddas. 
3. Klicka på knappen _Pausa_.

### Förväntat resultat
- Knappen ändras till grön färg, ny ikon och text.
- Ladda om sidan och bekräfta att ändringen är gjord.
- Klicka på menyn _Mina schemaläggningar_.
- Bekräfta att den valda raden i tabellen har en gul färg för att indikera att schemaläggningen är pausad.
---

### Test #7
**Starta en schemaläggning**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  
>  En pausad schemaläggning kommer inte köras vid schemaläggningstillfället.

### Förkrav
1. [Schemaläggning Test #6 - Pausa en schemaläggning](#Test-6)

### Instruktion
1. Inne på den valda schemaläggningen från [test #6 (pausa en schemaläggning)](#Test-6)
2. Klicka på knappen _Starta_.

### Förväntat resultat
- Knappen ändras till gul färg, ny ikon och text.
- Ladda om sidan och bekräfta att ändringen är gjord.
- Klicka på menyn _Mina schemaläggningar_.
- Bekräfta att den valda raden i tabellen **inte** har en gul färg för att indikera att schemaläggningen är igång.

---

### Test #8
**Radera sparade schemaläggningar**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  

### Förkrav
1. [Schemaläggning Test #2 - Lista sparade schemaläggningar](#Test-2)

### Instruktion
1. 1. Klicka på knappen med det röda X:et i kolumnen _Radera_.
	2. Klicka på den röda knappen _Radera_ i popup-rutan som frågar om du verkligen vill radera.  

Eller

2. 1. Klicka på en rad i tabellen _Mina schemalagda arkiveringar_.
	2. En ny sida laddas. 
	3. Klicka på den röda knappen _Radera_.
	4. Klicka på den röda knappen _Radera_ i popup-rutan som frågar om du verkligen vill radera.

### Förväntat resultat
1. * En notifikation som indikerar att en schemaläggning är **raderad**.
	* Den valda raden är borttagen.

Eller

2. * Du blir skickad tillbaka till tabellen _Mina schemalagda arkiveringar_.
	* En notifikation som indikerar att en schemaläggning är **raderad**.
	* Den valda raden är borttagen.

---

### Test #9
**Lista arkiveringshistorik per schemaläggning**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  

### Förkrav
1. Se till att ha minst 2 olika schemaläggningar. [Schemaläggning Test #1 - Schemalägg en arkivering](#Test-1)

### Instruktion
1. Välj en av schemaläggningarna.
2. Se till att inställningen _Skicka notifikationer_ är igång (ikryssad och sparad).
3. Kör [test #5 (Kör en schemaläggning)](#Test-5) på den valda schemaläggningen.

### Förväntat resultat
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats.
* Ladda om sidan med den valda schemaläggningen.
* Bekräfta att en ny rad i tabellen _Mina tidigare arkiveringar_ har tillkommit.
* Bekräfta att den inte finns i någon annan schemaläggning.

---
