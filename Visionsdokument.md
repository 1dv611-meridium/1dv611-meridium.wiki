# Bakgrund och problembeskrivning
Meridiums kunder har ofta krav på att säkerhetskopiera sina webbplatser. För att utföra detta använder Meridium en tredjepartsprodukt som heter HTTrack. Produkten skapar statiska HTML-filer av webbplatsen som sedan kan brännas på en DVD-skiva och skickas till kund. 

Önskvärt scenario är att skapa en webbtjänst som kunder kan prenumerera på som automatiskt säkerhetskopierar deras webbplats. Webbtjänsten sparar säkerhetskopiorna i ett arkiv där kunden kan ladda ner dessa. 

* Problem: Idag sköter Meridium arkiveringen åt sina kunder vilket innebär att det tar upp tid för Meridium. 

* Lösning: För att underlätta både för kunden och Meridium, vill Meridium erbjuda kunden en webbtjänst där kunden kan arkivera sin webbplats själv. Eftersom kunden kommer att bestämma när den vill att arkiveringen ska ske kommer processen att ske per automatik och på grund av det - underlätta för Meridium och kunden. 
 
* Användargrupper: Meridiums kunder.
 
# Baskrav
* Kund ska kunna arkivera sin webbplats
* Arkiveringen sker genom schemaläggning från kunden
* Användarhantering

# Marknad
Konkurrerande och liknande system -[Archiwwwe](https://archiwwwe.com/) och det systemet som Meridium använder sig utav idag: [HTTrack ](https://www.httrack.com/). 
* Archiwwwe: Archiwwwe är ett företag
* HTTrack: BESKRIV HTTRACK

# Teknik 

* Programspråket Javascript
* Plattformen Node.js
* Ramverket Express 
* Css-ramverk Bulma
* View engine, Handlebars 
* Linux server