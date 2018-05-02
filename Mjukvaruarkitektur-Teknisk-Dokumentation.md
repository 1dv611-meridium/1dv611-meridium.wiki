# Mjukvaruarkitektur/Teknisk Dokumentation

I denna dokumentation kommer det gå att läsa hur vår applikation är uppbyggd och vilka tekniker vi har valt att arbeta med när vi utvecklat vår applikation.

## Vad kommer att byggas?

Vi kommer att bygga en webbapplikation som är tillgänglig genom en webbläsare. Baskraven för applikationen är att det ska vara möjligt att arkivera, schemalägga arkivering, få notifikationer av arkivering samt användarhantering.

Se [Projektplan](Projektplan) och [Visionsdokument](Visionsdokument) för mer information om bakgrund och baskrav.

## Vilka tekniker kommer att användas?

### Klient

#### HTML
_Version: HTML5_  

#### CSS
_Version: CSS3_  
Används för att skapa struktur och utseendet på webbplatsen.

#### Bulma
_Version: 0.6.2_  
Ramverk för CSS.

#### JavaScript
_Version: ECMAScript 6_  
JavaScript kommer att användas för att skapa viss front-end funktionalitet.

### Server

#### Raspberry Pi
_Modell: Raspberry Pi 3 Model B_  
Utvecklingsserver och hårdvara som ska användas för att köra och testa applikationen under utvecklingen.

#### Raspbian
_Version: April 2018_  
Operativsystem till Raspberry Pi som används för att köra applikationen.

#### Node.js
_Version: 8.11.1_  
Plattform för att skapa applikationen.

#### Express
_Version: ^4.16.3_  
Ramverk för att skapa applikationen.

#### MondoDB
_Version: 3.6_  
MongoDB kommer att användas som databas för att spara användarinformation, arkiveringsinställningar och schemaläggningar.

#### Handlebars
_Version: ^3.0.0_  
Handlebars kommer att användas för att hantera och rendera vyer ("view engine"). För att undivka att kod upprepas ska kod delas upp i partials.

#### Httrack
_Version: 3.49-2 (05/20/2017)_  
Httrack kommer att användas som ett verktyg för att arkivera webbplatser.

### Övriga tekniker

#### npm
_Version: 5.6.0_  
Pakethanterare för JavaScript. Se [package.json](https://github.com/1dv611-meridium/1dv611-meridium/blob/master/package.json) för en lista över alla paket som används i applikationen.

#### Kodstandard
För att få en enhetligt kod används en kodstandard. [Denna fil](https://github.com/1dv611-meridium/1dv611-meridium/blob/master/.eslintrc.json) beskriver kodstandarden.

#### Git
_Version: 2.16_  
För versionshantering av källkod kommer Git att användas.

### Hur resonerade vi vid val av tekniker?

Vår kund har inga krav på de tekniker som ska användas. Vid val av teknik har vi utgått från baskraven och sett till att alla baskrav går att implementeras med våra teknikval. Vi anser alltså att samtliga baskrav är “arkitekturellt signifikanta”.

Vi ansåg också att det är viktigt att alla i gruppen hade erfarenhet av och kände sig bekväma med de tekniker vi valde. Samtliga i gruppen har därför tidigare erfarenheter av de tekniker vi valt

### Varför valde vi Httrack?

Som vi skrev ovan har alla i gruppen tidigare erfarenhet av de tekniker vi valt. Att arkivera webbsidor är dock nytt för oss allihopa och ingen av oss har därför någon tidigare erfarenhet av arkiveringsverktyg. Vår kund har inget krav på vilket arkiveringsverktyg vi ska använda.

Anledningen till att vi valde Httrack för att utföra arkiveringar är att det är det verktyg som vår kund använder sig av idag. Genom att använda Httrack kommer kunden därför ha en bättre förståelse för hur arkiveringen sker och vilka inställningsmöjligheter som finns. Att använda Httrack ger oss dessutom möjlighet att fråga vår kund om vi behöver hjälp angående Httrack.

För att lära oss hur Httrack fungerar kommer vi att läsa dess [dokumentation](https://www.httrack.com/html/index.html) och utföra testarkiveringar.

## Hur ska teknikerna användas för att lösa baskraven?

### Baskrav #1: Arkivering av webbplats

För att göra arkiveringen kommer verktyget [Httrack](https://www.httrack.com/) att användas. Httrack finns tillgänglig till Windows, MacOS och Linux. Httrack har en mängd inställningsmöjligheter som gör det möjligt att anpassa hur arkiveringen ska ske och hur de resulterande statiska filerna ska vara strukturerade.

Efter att ha experimenterat med Httrack kan vi konstatera att det är stor variation på storleken på de resulterande statiska filerna. Vår utvecklingsserver har 8 GB i lagringkapacitet vilket vi anser vara tillräckligt under utvecklingen av applikationen.

Httrack kommer att installeras lokalt på vår utvecklingsserver. Genom Nodejs och [Child Processes](https://nodejs.org/api/child_process.html) är det sedan möjligt att kommunicera med Httrack. Vi kommer att bygga en "httrack-wrapper" som kommer vara ett gränssnitt som applikationen kan använda för att göra arkiveringar.

### Baskrav #2: Schemaläggning av arkivering

Arkiveringar som ska vara schemalagda kommer att ha arkiveringstider sparade i vår databas. För att utföra en schemalagd arkivering kommer vår Express-server att i vissa intervaller kolla i databasen om det finns några arkiveringar som ska utföras och sedan kommunicera med httrack-gränssnitt för att utföra arkiveringar.

För att göra schemaläggningen har vi valt att använda npm-paketet [node-schedule](https://www.npmjs.com/package/node-schedule). Schemaläggning sker i intervallerna varje dag, varje vecka eller varje månad. Varje dag klockan 03.00 kommer applikationen utföra de arkiveringar som är schemalagda.

### Baskrav #3: Användarhantering

I applikationen ska det vara möjligt att registrera och logga in en användare.

När en användare registrerar sig på webbplatsen kommer användaruppgifter sparas i MongoDB.

När en användare loggar in kommer sessionsdata om användaren sparas i en cookie på klienten. Denna cookie kommer sedan användas för att identifiera om användaren är inloggad eller ej. Npm-paketet [cookie-session](https://www.npmjs.com/package/cookie-session) kommer att användas för att hantera sessionen.

### Baskrav #4: Notifikationer

När en arkivering är utförd ska en mejl-notifikation skickas. För att skicka mejl kommer npm-paketet [nodemailer](https://www.npmjs.com/package/nodemailer) användas.

## Flöden i applikationen

### Huvudflöde

Denna bild beskriver hur de olika subsystemen i applikationen kommunicerar med varandra.

[[/images/flow.png|Huvudflöde]]

## Hur kommer jag igång med utvecklingsmiljön?

För att börja arbeta med applikationen lokalt på din dator går det att klona vårt git repo från Github.

```
git clone https://github.com/1dv611-meridium/1dv611-meridium.git
```

Följ sedan anvisningarna i README.md.
