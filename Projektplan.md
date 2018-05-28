##  Meridium 

### Kund
Meridium, niklas@meridium.se

### Uppdragstagare och kontaktuppgifter

* Frida Melin, fm222gn@student.lnu.se
* Simon Österdahl, so222et@student.lnu.se
* Robin Nowakowski, rn222hk@student.lnu.se
* Alex Naga, an222zd@student.lnu.se
* Rosa Ekström, re222gr@student.lnu.se

## Bakgrund

#### Vad vill Meridium att vi ska göra?

Önskvärt scenario är att skapa en webbtjänst som automatiskt kan säkerhetskopiera en webbplats. Webbtjänsten ska spara säkerhetskopiorna i ett arkiv där kunden kan ladda ner dessa. Användarna av tjänsten ska kunna prenumerera på tjänsten och även kunna schemalägga arkiveringen. 

#### Vad är problemet?

Meridiums kunder har ofta krav på att på att säkerhetskopiera sina webbplatser. För att utföra detta använder Meridium på tredjepartsprodukt som heter HTTrack. Produkten skapar statiska html-filer av webbplatsen som sedan kan brännas på en DVD-skiva och skickas till kund. Meridium vill ha en egen applikation med samma funktionalitet. 

#### Vem/vilka grupper av slutanvändare finns det?

Meridiums kunder i den offentliga sektorn. 

#### Några specifika mätbara mål som kan formuleras?

* Som Meridium kunna via ett webbgränssnitt ange en URL som ska arkiveras

* Som användare av tjänsten kunna ladda hem tidigare arkiveringar

* Som användare av tjänsten kunna ange särskilda inställningar för att anpassa "min" arkivering 

* Som extern (ny) kund kunna registrera sig på tjänsten för att arkivera sin webbplats 

* Som användare bli notifierad när en arkivering är färdig

* Som användare av tjänsten kunna förhandsgranska en arkivering direkt i tjänsten

* Som ägare av tjänsten kunna sätta upp olika "payment"-plans med olika features 

* Som användare av tjänsten kunna se historik över tidigare arkiveringar

* Som användare av tjänsten kunna radera tidigare arkiveringar

* Som användare av tjänsten kunna lägga till flera webbplatser som ska arkiveras

* Som ägare av tjänsten kräva att användaren verifierar att de äger webbplatserna de vill arkivera 


För att se mer specifik backlog https://github.com/meridium/indigo-riot/issues 


#### Finns det liknande system som man kan jämföra med?

Vi nämner dessa system i vårt [visionsdokument](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Visionsdokument) under rubriken "Marknad". 

#### Vilka baskrav finns på applikationen som löser problemet för slutanvändarna på ett med hänsyn till liknande system är unika?
Vi nämner våra baskrav i vårt [visionsdokument](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Visionsdokument) under rubriken "Baskrav". 

## Syfte
Syftet med projektet är att underlätta arbetet för Meridium som nu gör arkiveringen åt sina kunder manuellt. Tanken är att det även ska underlätta för Meridiums kunder som kan schemalägga sina arkiveringar, och därför få webbsidan arkiverad utan att behöva tänka på det. 

## Övergripande mål
Målet är att vi ska leverera en tjänst som kan arkivera webbsidor, vi ska även kunna filtrera vad som ska arkiveras med hjälp av olika inställningar. Visionen är att vi ska leverera en så färdig tjänst som möjligt, det stora målet är att Meridium ska kunna använda vår webbtjänst i framtiden. 


## Resurser

Vi är 5 personer i gruppen och vi ska lägga 180 timmar var. 180 * 5 = 900 timmar.

Vilka tekniker som används finner ni i vår [tekniska dokumentation](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Teknisk-Dokumentation)

## Storleksuppskattningar

Då ingen i gruppen har någon erfarenhet av att arbeta med ett tredjepartsprogram så som HTTrack, kan vi inte bedöma hur stort eller litet detta projekt kommer att bli. Vi har heller ingen erfarenhet av att bygga tjänster som denna. Det är också därför vi börjar med Construction-fasen så tidigt som möjligt i projektet. 


## Tidsplan med milstolpar
Gruppen jobbar i iterationer. Varje vecka är en iteration som börjar på måndag och slutar på fredag. Vi kommer att arbeta på campus måndag, onsdag och torsdag. Vi har även handledarmöten på måndagar med vår handledare Tobias för att göra avstämningar och eventuellt bolla idéer. 

När det kommer till kunden ska vi ha fysiskt möte varannan vecka för att visa hur långt vi kommit, om vissa krav ska läggas på, ändras eller liknande. Vi planerar att följa kursens milstolpar som ni ser här nedan. Vi har som mål att arbeta bort så mycket som möjligt varje vecka, vi sätter därför upp nya mål varje dag, se gärna vår [tidsplan.](https://docs.google.com/spreadsheets/d/1H1YKhLxj5XZepDuEH8kkWQ6XMUGZhQgbUEnNjU_mhvE/edit#gid=0) Det kan då innebära att vi ligger före kursens planering. Tabellen nedan visar upp kursens tänkta planering i kolumnen "Fas" och vart vi egentligen ligger i kolumnen "Verklig fas". 

|Vecka|Fas|Verklig fas|Kund|
|----|-------|---------|---------|
|12|Uppstart|Uppstart||
|13|Inception|Inception + construction|Informationsmöte|
|14|Inception|Inception + construction||
|15|Elaboration|Elaboration + construction|Leverans|
|16|Elaboration|Elaboration + construction||
|17|Elaboration|Elaboration + construction|Leverans|
|18|Construction|Construction||
|19|Construction|Construction||
|20|Construction|Construction|Leverans|
|21|Transition|Transition||
|22|Transition|Avslut|Redovisning|

_Vecka 20 då vi hade slutleverans till kund levererade vi Realease 1.3, kunden kommer även att vara med på vår slutpresentation den 29/5 då vi presenterar Release 1.5_

#### Arbetsrutiner
När vi i gruppen upptäcker buggar eller saker som vi glömt skapar vi en Issue [här](https://github.com/1dv611-meridium/1dv611-meridium/issues). Vill man börja arbeta med en issue tilldelar man den till sig, det eliminerar risken av att två gruppmedlemmar arbetar med samma issue. 


## Kommunikationsplan

#### Hur ska vi kommunicera med Meridium?

Som redan nämnt kommer vi att försöka ha fysiska möten med Meridium varannan vecka, mellan mötena kommunicerar vi i den gemensamma Slack-kanalen.

#### Hur ska vi kommunicera med varandra?

Eftersom vi sitter tillsammans på campus tre dagar i veckan sker mycket av vår kommunikation genom samtal. 
Vi har även skapat en gruppchatt på Facebook Messenger där vi kommunicerar med varandra. 


## Projektorganisation
Webbtjänsten har vi döpt till **Arkivdium**. 
Gruppen som utvecklar tjänsten är: 
* Frida
* Simon
* Robin
* Alex
* Rosa

## Ansvarsfördelning

* Frida Melin, Projektledare
* Simon Österdahl, Teknisk ansvarig
* Robin Nowakowski, Testansvarig
* Alex Naga, Kund- och kravansvarig
* Rosa Ekström, Kund- och kravansvarig