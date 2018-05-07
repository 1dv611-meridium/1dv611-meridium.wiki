## Inledning
**Bakgrund**

När Meridium arkiverar sina kunders webbplatser har de använt något som heter HTTrack. Arkiveringen innebär att Meridium manuellt går in och arkiverar kundens webbplats med en avtalad tidsintervall. Meridium vill därför göra en webbtjänst där schemaläggningen för arkivering sker automatiskt och bestäms utav kunden. 

Webbtjänstens vision är att man ska kunna skapa en användare som kan logga in, autentisera att kunden äger webbplatsen, fylla i inställningar för just denna arkivering, välja vilket tidsintervall webbplatsen ska arkiveras. Samt genomföra arkiveringen på egen hand genom att skicka iväg formuläret.

### **Begränsningar**
Vår kund Meridium gav oss fria händer hur vårt problem skulle lösas, därför har vi inga begränsningar inom språk, teknik, ramverk etc. Den enda begränsningarna som sätts är vad gruppen gemensamt kommer fram till. 

### **Projektkrav**
Finns inga krav på varken projektmodell eller struktur från kund. Men det finns krav från handledaren att följande ska finnas: 
* Projektplan
* Risklista
* Iterationsplan
* Vision 
* Kravspecifikation
* Mjukvaruarkitektur/ teknisk dokumentation 
* Testspecifikation
* Testrapport
* Tidsrapport 


### **Funktionella krav**

| [Baskrav](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Visionsdokument#baskrav)      | Baskrav | ID  | Prio  | Status      | Beroenden                    | Test case |
|-------------------------------------------------------------------------------------------------|---------|-----|-------|-------------|------------------------------|----|
| **Arkivering**                                                                                  |         | 1   |       |             |                              |
| Som användare av tjänsten kunna via ett webbgränssnitt ange en URL som ska arkiveras            | 1       | 1.1 | Hög   | Klart       | 3.2                          |
| Arkiveringen resulterar i en komprimerad fil                                                    | 1       | 1.2 | Hög   | Klart       | 1.2, 1.8, 1.9, 3.2           |
| Arkiveringen resulterar i surfbar statisk kopia av webbplatsen med tillhörande filer och bilder | 1       | 1.3 | Hög   | Klart       | 1.8, 1.9, 3.2                |
| Som användare av tjänsten kunna ange särskilda inställningar per arkivering                     | 1       | 1.4 | Hög   | Klart    | 1.8, 1.9, 3.2                |
| Som användare av tjänsten kunna förhandsgranska en arkivering direkt i tjänsten                 | 1       | 1.5 | Låg   | Klart | 1.1, 1.2, 3.2                |
| Som användare av tjänsten kunna ladda hem tidigare arkiveringar                                 | 1       | 1.6 | Hög   | Klart    | 1.1, 1.2, 3.2                |
| Som användare av tjänsten kunna lägga till flera webbplatser som ska arkiveras                  | 1       | 1.7 | Medel | Klart    | 1.3, 1.8, 1.9, 3.2           |
| Som användare av tjänsten kunna radera tidigare arkiveringar                                    | 1       | 1.8 | Medel | Klart       | 3.2                          |
| Verifiering av äganderätt av webbplats                                                          | 1       | 1.9 | Låg   | Ej påbörjad | 1.8, 3.2  
|             |                              |
| **Schemaläggning**                                                                              |         | 2   |       |             |                              |
| Som användare av tjänsten kunna schemalägga sina arkiveringar                                   | 2       | 2.1 | Hög   | Klart | 1.3, 1.8, 1.9, 3.2           |
|                                                                                                 |         |     |  
| **Användarhantering**                                                                           |         | 3   |       |             |                              |
| Endast autentiserade användare ska ha åtkomst till sina egna arkiveringar inkl. historik        | 3       | 3.1 | Medel | Klart | 3.2                          |
| Möjlighet att logga in en användare                                                             | 3       | 3.2 | Medel | Klart    |                              |
| Möjlighet att logga ut en användare                                                             | 3       | 3.3 | Låg   | Klart | 3.2                          |
| Möjlighet att radera en användare                                                               | 3       | 3.4 | Låg   | Ej påbörjad | 3.2                          |
| Möjlighet att skapa en användare                                                                | 3       | 3.5 | Medel | Klart    |                              |
| Möjlighet att uppdatera kontoinformation                                                        | 3       | 3.6 | Låg   | Klart | 3.2                          |
|                                                                                                 |         |     |       |             |                              |     |             |                              |
| **Notifikationer**                                                                              |         | 4   |       |             |                              |
| Som användare bli notifierad via email när en arkivering är färdig                              | 4       | 4.1 | Medel | Klart       | 1.1, 1.2, 1.3, 1.8, 1.9, 3.2 |
|                                                                                                 |         |     |       |             |                              |
| **Övrigt**                                                                                      |         | 5   |       |             |                              |
| Som ägare av tjänsten kunna sätta upp olika "payment"-plans med olika features                  | -       | 5.1 | Låg   | Ej påbörjad | 3.2                          |


### **Kvalitétskrav**

|      | Baskrav | ID  | Prio  | Status      | Beroenden                    | Test case |
|-------------------------------------------------------------------------------------------------|---------|-----|-------|-------------|------------------------------|----|
| **Design**                                                                                      |         | 6   |       |             |                              |
| Enkel design                 | -       | 6.1 | Låg   | Påbörjad |                           |
|             |                              |
| **Tester**                                                                                      |         | 7   |       |             |                              |
| Se till att det finns tester för alla usecases                  | -       | 7.1 | Låg   | Påbörjad |                          

**Baskrav 1 - Arkivering**

En användare ska kunna arkivera en eller webbplatser genom att fylla er arkiveringsformuläret.
Arkiveringsformuläret innehåller input för följande:

*Standardinställningar*
* En huvuddomän att arkivera
* En subdomän att arkivera
* Sidor som ska exkluderas
* Inställningar för robots.txt och meta-taggar
* Sidstruktur (hur man vill att arkiveringsstrukturen ska se ut)

*Avancerade inställningar*

* Rådata

Här kan man som användare välja om man ska ha standardinställningar eller avancerade inställningar. På standardinställningar får man val och fylla i vad man vill ha och inte. Det är en mall för folk som inte är så insatta. För den erfarne programmeraren kan man istället välja avancerade inställningar där man skickar in "rådata" som hen självmant väljer. Senare är tanken att endast administratören ska kunna använda sig av rådata alternativet.

*För båda*

* E-post 

Man behöver fylla i e-post vare sig man väljer standardinställningar eller avancerade inställningar. 


**Baskrav 2 - Schemaläggning**

Användaren ska kunna schemalägga hur ofta arkiveringen av den valda webbplats ska ske.

**Baskrav 3 - Användarhantering**

Användaren ska kunna 
* Skapa en användare
* Logga in med den användaren
* Ändra lösenord (när man ändrar lösenord klickar man på min profil, skriver in sitt gamla och nya lösenord två gånger samt klicka på knappen uppdatera.
* Få ett återställningsmejl om man glömt lösenord - klickar på "glömt lösenord?", skriver in din registrerade mejladress, får ett mejl med en återställningslänk, klickar på den (OBS! Endast individuell) fyller i nytt lösenord två gånger och sedan bekräftar det genom att klicka på "uppdatera".

**Baskrav 4 - Notifikationer**

Användaren ska få ett mejl till den angivna e-post-adressen att arkivering av den valda webbplatsen är klar. 

**ID 6 - Användarvänlighet**

Webbtjänsten ska vara så minimalistisk som möjligt och gränssnittet ska vara okomplicerad och enkel för användaren att förstå. Meridium har inga krav på stilmall eller liknande. Gruppen använder sig dock av css-ramverket Bulma.

### Dokumentation
Efter projektet ska Meridium enkelt kunna fortsätta underhålla webbtjänsten på egen hand och därför bör koden vara strukturerad, minimalisk och tydlig med kommentarer, block och namn som är relaterade till vad den gör.

### Leveransvillkor
Projektet ska enligt LNU och vår handledare Tobias vara klart den .... och det innebär att samma slutdatum gäller för slutleveransen till Meridium.


### Roller och behörighet
||Administratör|Kund|
|---|-----|-----|
|**Skapa konto**|x|x|
|**Logga in**|x|x|
|**Byta lösenord**|x|x|
|**Logga ut**|x|x|
|**Arkivera med standardinställningar**|x|x|
|**Arkivera med avancerade inställningar**|x||
||||

