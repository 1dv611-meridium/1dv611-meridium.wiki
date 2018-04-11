# Mjukvaruarkitektur/Teknisk Dokumentation

I denna dokumentation kommer det gå att läsa hur vår applikation är uppbyggd och vilka typer av tekniker vi har valt att arbeta med när vi utvecklat vår applikation.

## Vad kommer att byggas?

Vi kommer att bygga en webbapplikation som är tillgänglig genom en webbläsare. Baskraven för applikationen är att det ska vara möjligt att arkivera, schemalägga arkivering, få notifikationer av arkivering samt användarhantering.

## Vilka tekniker kommer att användas?

Vid val av teknik har vi utgått från baskraven och sett till att alla baskrav går att implementeras med våra teknikval. Vi anser alltså att samtliga baskrav är “arkitekturellt signifikanta”.

Vi ansåg också att det är viktigt att alla i gruppen hade erfarenhet av och kände sig bekväma med de tekniker vi valde. Samtliga i gruppen har därför tidigare erfarenheter av de tekniker vi valt.

### Klient

* HTML
* CSS
* JavaScript - [LÄNK](https://github.com/1dv611-meridium/1dv611-meridium/blob/master/.eslintrc.json) till fil för hantering av kodstandard, kräver att tillägget ESLint installerat
* Bulma - CSS-ramverk

### Server

* Nodejs - plattform för att skapa backend
* npm - pakethanterare för JavaScript
* Express - ramverk för att skapa routes och API
* MondoDB - databas
* Handlebars - view engine
* Httrack - verktyg för att arkivera webbsidor

## Hur ska teknikerna användas för att lösa baskraven?

### Arkivering

För att göra arkiveringen kommer verktyget Httrack att användas. Httrack är ett verktyg som arkiverar webbplatser och sparar statiska filer. Httrack finns tillgänglig till Windows, MacOS och Linux.

Vi kommer att skapa ett webapi som kommer vara ett lager ovanför Httrack. Vår webbapplikation kommer att använda detta api för att göra arkiveringar. Vårt httrack-webapi kommer att skapas med hjälp av Express.

### Schemaläggning av arkivering

Arkiveringar som ska vara schemalagda kommer att ha arkiveringstider sparade i vår databas. För att utföra en schemalagd arkivering kommer vår Express-server att i vissa intervaller kolla i databasen om det finns några arkiveringar som ska utföras och sedan kommunicera med httrack-api för att utföra arkiveringar.

### Notifikationer

När en arkivering är utförd ska en mejl-notifikation skickas. Det finns flera npm-paket som tillhandahåller denna funktionalitet.

### Användarhantering

Användarhantering kommer att ske genom att skapa routes i Express och spara användaruppgifter i databasen.

## Hur kommer jag igång med utvecklingsmiljön?

För att börja arbeta med applikationen lokalt på din dator går det att klona vårt git repo från Github.

```
git clone https://github.com/1dv611-meridium/1dv611-meridium.git
```

Följ sedan anvisningarna i README.md.

## Versionshantering

För versionshantering av källkod använder vi Git.