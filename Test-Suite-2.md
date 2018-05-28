# Schemaläggning
Info om kolumnerna i tabellen nedan
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes

|   Id  | Namn                                                    | Krav                                                                                               | Datum      | Status  |
|:-----:|---------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------|---------|
|   1   | [Schemalägg en arkivering](#test-1)                     | [2.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) | 2018-05-14 | Godkänd |
|   2   | [Schemalägg en avancerad arkivering](#test-2)           | [2.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) | 2018-05-14 | Godkänd |
|   3   | [Pausa en schemaläggning](#test-3)                      |                                                                                                    | 2018-05-14 | Godkänd |
|   4   | [Starta en schemaläggning](#test-4)                     |                                                                                                    | 2018-05-14 | Godkänd |
|   5   | [Radera sparade schemaläggningar](#test-5)              |                                                                                                    | 2018-05-14 | Godkänd |
|   6   | [Lista arkiveringshistorik per schemaläggning](#test-6) | [3.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) | 2018-05-14 | Godkänd |

---

### Test #1 
**Schemalägg en arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18   
> Användaren ska kunna schemalägga hur ofta arkiveringen av den valda webbplatsen ska ske.

### Postman
Test 4.1 - 4.3

### Förkrav
1. [Användarhantering Test #3 - Logga in](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3#Test-3)

### Instruktion
1. Klicka på menyn _Arkivera_.
2. Bekräfta att fliken _Inställningar_ och inte _Avancerade inställningar_ är vald.
3. Ange en webbadress till en webbplats som skall arkiveras i fältet _Huvuddomän_.
4. Lämna fälten _Subdomäner_ och _Sidor att exkludera_ tomma, resten av de _extra inställningarna_ kan vara de förinställda värdena.
5. Välj ett alternativ på inställningen _Schemaläggning_
6. Kontrollera att fältet _E-post_ är ifyllt med den e-postadressen du registrerade dig med.
7. Klicka på knappen _Arkivera_.

### Förväntat resultat
- Sidan laddas om.
- En notifikation som indikerar att en arkivering är **sparad**.
- Klicka på menyn _Mina arkiveringar_, bekräfta att en ny rad visas med kolumnen _Senast uppdaterad_ var bara för några sekunder sedan.
- Bekräfta att kolumnen _Schemalagd_ visar det val du gjorde.
- Klicka på den nyss gjorda schemaläggningen, bekräfta att knapparna _Arkivera nu_, _Pausa_ och _Radera_ syns.
- En schemaläggning körs kl 03, varje dag, varje måndag eller sista måndagen i månaden. (kontrollerat 2018-05-18)
- Bekräfta att nedräkningen _X timmar/dagar kvar till nästa arkivering_ stämmer.

---

### Test #2  
**Schemalägg en avancerad arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18  
> Användaren ska kunna schemalägga hur ofta arkiveringen av den valda webbplatsen ska ske.  
> Under fliken _Avancerade inställningar_ kan man skriva avancerade kommandon (s.k. "rådata") som skickas direkt till HTTrack. Senare är tanken att endast administratören ska kunna använda sig av rådata alternativet.

Exempel på kommandon:  
Vanligt kommando: `DIN_WEBBADRESS_HÄR -s0 -N0 -A100000000000 -%c10 -C0 -f2 -q`  
Förhandsgranska: `DIN_WEBBADRESS_HÄR -* +*.html +*.css +*.js "+*.jpg*[<150]" "+*.png*[<150]"`  
Mer kommandon och en detaljerad beskrivning finns på [HTTrack User Guide](http://www.httrack.com/html/fcguide.html).

### Postman
Test 5.1 - 5.3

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
- Klicka på den nyss gjorda schemaläggningen, bekräfta att knapparna _Arkivera nu_, _Pausa_ och _Radera_ syns.
- En schemaläggning körs kl 03, varje dag, varje måndag eller sista måndagen i månaden. (kontrollerat 2018-05-18)
- Bekräfta att nedräkningen _X timmar/dagar kvar till nästa arkivering_ stämmer.

---

### Test #3
**Pausa en schemalagd arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18  
> En pausad schemaläggning kommer inte köras vid schemaläggningstillfället.

### Förkrav
1. [Arkivering Test #5 - Lista sparade arkiveringar](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#Test-5)

### Instruktion
1. Klicka på en rad i tabellen _Mina arkiveringar_ vars kolumn _Schemalagd_ inte har värdet _Ingen_.
2. En ny sida laddas. 
3. Klicka på knappen _Pausa_.

### Förväntat resultat
- Knappen ändras till grön färg, ny ikon och text under knappen som indikerar att en arkivering är pausad.
- Ladda om sidan och bekräfta att ändringen är gjord.
- Klicka på menyn _Mina arkiveringar_.
- Bekräfta att den valda raden i tabellen har en gul färg för att indikera att schemaläggningen är pausad.
- För att testa att den verkligen inte körs så är programmet inställt på att en schemaläggning körs kl 03, varje dag, varje måndag eller sista måndagen i månaden. (kontrollerat 2018-05-18)

---

### Test #4
**Starta en schemalagd arkivering**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18  
>  En pausad schemaläggning kommer inte köras vid schemaläggningstillfället.

### Förkrav
1. [Schemaläggning Test #3 - Pausa en schemalagd arkivering](#Test-3)

### Instruktion
1. I listan _Mina arkiveringar_, klicka på den gula raden dvs. schemaläggningen från [Test #3 - Pausa en schemalagd arkivering](#Test-3).
2. En ny sida laddas.
3. Klicka på knappen _Starta_.

### Förväntat resultat
- Knappen ändras till gul färg, ny ikon och text under knappen som indikerar tid tills nästa arkivering.
- Ladda om sidan och bekräfta att ändringen är gjord.
- Klicka på menyn _Mina arkiveringar_.
- Bekräfta att den valda raden i tabellen **inte** har en gul färg för att indikera att schemaläggningen är igång.
- För att testa att den verkligen inte körs så är programmet inställt på att en schemaläggning körs kl 03, varje dag, varje måndag eller sista måndagen i månaden. (kontrollerat 2018-05-18)

---

### Test #5
**Radera sparade schemaläggningar**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-18  

### Förkrav
A1. Klicka på menyn _Mina arkiveringar_.

Eller

B1. [Arkivering Test #5 - Lista sparade arkiveringar](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#Test-5)

### Instruktion
A1. Klicka på knappen med det röda X:et i kolumnen _Radera_.  
A2. Klicka på den röda knappen _Radera_ i popup-rutan som frågar om du verkligen vill radera.  

Eller

B1. Klicka på en rad i tabellen _Mina schemalagda arkiveringar_.  
B2. En ny sida laddas.  
B3. Klicka på den röda knappen _Radera_.  
B4. Klicka på den röda knappen _Radera_ i popup-rutan som frågar om du verkligen vill radera.  

### Förväntat resultat
A
* En notifikation som indikerar att en schemaläggning är **raderad**.
* Den valda raden är borttagen.

Eller

B
* Du blir skickad tillbaka till tabellen _Mina schemalagda arkiveringar_.
* En notifikation som indikerar att en schemaläggning är **raderad**.
* Den valda raden är borttagen.

---

### Test #6
**Lista arkiveringshistorik per schemaläggning**  
Skapad: 2018-05-10   
Uppdaterad: 2018-05-10  

### Förkrav
1. Se till att ha minst 2 olika schemaläggningar. [Schemaläggning Test #1 - Schemalägg en arkivering](#Test-1) eller [Schemaläggning Test #2 - Schemalägg en avancerad arkivering](#Test-2)

### Instruktion
1. Välj en av schemaläggningarna.
2. Se till att inställningen _Skicka notifikationer_ är igång (ikryssad och sparad).
3. Kör [Arkivering Test #9 - Kör en tidigare arkivering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#Test-9) på den valda schemaläggningen.

### Förväntat resultat
* Efter en stund (beroende på angiven hemsida) skall en e-post ha skickats.
* Ladda om sidan med den valda schemaläggningen.
* Bekräfta att en ny rad i tabellen _Mina tidigare arkiveringar_ har tillkommit.
* Bekräfta att den inte finns i någon annan schemaläggning.

---