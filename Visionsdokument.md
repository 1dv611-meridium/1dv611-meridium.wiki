[Meridium har godkänt detta visionsdokument (pdf)](files/MeridiumGodkant.pdf "MeridiumGodkant PDF")

# Meridium
Företaget som vi arbetar tillsammans med heter Meridium och finns i Kalmar och Stockholm. Meridium skapar digitala tjänster åt sina kunder som främst finns i den offentliga sektorn.

[Här kan du läsa mer!](https://www.meridium.se/)


# Bakgrund och problembeskrivning
Meridiums kunder har ofta krav på sig att säkerhetskopiera sina webbplatser. För att utföra detta använder Meridium en tredjepartsprodukt som heter HTTrack. Produkten skapar statiska HTML-filer av webbplatsen som sedan kan brännas på en DVD-skiva och skickas till kund. 

Önskvärt scenario är att skapa en webbtjänst som kunder kan prenumerera på som automatiskt säkerhetskopierar deras webbplats. Webbtjänsten sparar säkerhetskopiorna i ett arkiv där kunden kan ladda ner dessa. 

* Problem: Idag sköter Meridium arkiveringen manuellt åt sina kunder vilket innebär att det tar upp tid för Meridium. 

* Lösning: För att underlätta både för kunden och Meridium, vill Meridium erbjuda kunden en webbtjänst där kunden kan arkivera sin webbplats själv. Eftersom kunden kommer att bestämma när den vill att arkiveringen ska ske, genom en schemaläggning, kommer processen att ske per automatik och på grund av det - underlätta för Meridium och kunden. 
 
* Användargrupper: Meridiums kunder, från den offentliga sektorn. 
 
# Baskrav
1. Kund ska själv kunna arkivera sin webbplats
2. Arkiveringen kan också ske genom schemaläggning
3. Användarhantering*
4. Notifikationer**

*_I ett senare skede kommer Meridium vilja ta betalt av sina användare och då krävs det bland annat att man sparar användarnas uppgifter. Meridium kommer även vilja att användaren kan visa att det är den som "äger" webbsidan den ska arkivera. Därför har vi lagt in **Användarhantering** som ett baskrav._

**_Eftersom arkiveringarna går att schemalägga ska användaren på något sätt bli notifierad när en arkivering har skett. På så sätt behöver inte användarna hålla koll på när schemaläggningen ska ske, utan de blir notifierade direkt när den är klar._

# Marknad

* [Archiwwwe](https://archiwwwe.com/): Archiwwwe är ett företag som fokuserar på arkivering av publika webbplatser. Tjänsten är en betaltjänst och går att använda löpande eller endast en gång. Archiwwwe erbjuder även tjänsten att kunna arkivera den egna delen av företagens sociala medier. 
Väljer du som företag att arkivera din webbplats en gång kan du antingen spara den hos Archiwwwe eller får du en kopia i en fil som du kan läsa i din webbläsare. Vi blev inspirerade av Archiwwwes användargränssnitt och kommer därför att ha deras design i tankarna när vi skapar vår webbtjänst. 

* [Cyotek Webcopy](https://www.cyotek.com/cyotek-webcopy): Webcopy skannar igenom specificerad webbplats och laddar ner innehållet till din hårddisk. Länkar till resurser så som bilder eller andra sidor ändras så den passar den lokala sökvägen. Möjlighet att ändra inställningar i programmet finns, du kan bland annat bestämma vilka sidor som ska laddas ner och inte.
Webcopy har svårt att ladda ner webbplatser som innehåller mycket Javascript. Webcopy laddar endast ner det som HTTP servern returnerar, inte källkoden. Tjänsten har svårt att skapa en funktionsduglig offline kopia av avancerade webbplatser. 


# Teknik 
Meridium satte inga krav på någon teknik förutom att det skulle vara en webbtjänst. 
För att se vilka tekniska val vi gjorde, läs gärna vår [tekniska dokumentation.](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Teknisk-Dokumentation)

_Frida Melin, Robin Nowakowski, Simon Österdahl, Rosa Ekström & Alex Naga,
**Linnéuniversitetet**_