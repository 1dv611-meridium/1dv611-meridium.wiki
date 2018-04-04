# Mjukvaruarkitektur/Teknisk Dokumentation

## Vad kommer att byggas?

Vi kommer att bygga en webbapplikation som är tillgänglig genom en webbläsare. Genom applikationen ska det vara möjligt att arkivera, schemalägga arkiveringar samt få notifikationer av arkiveringar. Applikationen ska även hantera användarhantering.

## Vilka tekniker kommer att användas?

### Klient

* HTML, CSS, JavaScript
* Bulma - CSS-ramverk

### Server

* Nodejs - plattform för att skapa backend
* Express - ramverk för att skapa routes och API
* Httrack - verktyg för att arkivera webbsidor
* 

## Hur ska teknikerna användas för att lösa baskraven?

För att göra arkiveringen kommer verktyget Httrack att användas. Httrack är ett verktyg som arkiverar webbplatser och sparar statiska filer. Httrack finns tillgänglig till Windows, MacOS och Linux.

Vi kommer att skapa ett webbapi som kommer vara ett lager ovanför Httrack.

Webbapplikationen som vi ska bygga kommer att vara ett lager ovanför Httrack. 

Vi kommer att bygga applikationen med arkitekturmönstret Model-View-Controller.

Vi kommer att använda JavaScript tillsammans med Nodejs och Express.

## Klient

Klienten kommer vara en webbapplikation kodad i HTML och CSS. Handlebars kommer att använda som "view engine".

På klienten använder vi CSS-ramverket Bulma.

Genom JavaScript kommer klienten att kommunicera med det API som kommer att skapas på servern.

## Server

Servern kommer att byggas med Nodejs och ramverket Express.

I Express skapas olika routes som hanteras av olika controllers.

Controllers kommer använda sig av modeller. Mejl och Httrack kommer att wrappas i form av modeller. Dessa modeller kan sedan användas av controllers.

Vi har valt att jobba pådet här sättet eftersom
komme igång med utvmiljä
tutprial
så här lägger vi till en feature "här lägger man in den koden..."