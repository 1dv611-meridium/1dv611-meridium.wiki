# Mjukvaruarkitektur

I detta dokument går det att läsa vilken arkitektur vi har valt att arbeta med, hur de olika subsystemen i applikationen kommunicerar med varandra och hur vår applikation är uppbyggd.

## Val av mjukvaruarkitektur

Vi har valt att arbeta med en MVC-liknande arkitektur. MVC ger en bra uppdelning mellan logik och presentation. Vi har alla i gruppen tidigare erfarenhet av denna arkitekturmodell.

## Flöden i applikationen

### Huvudflöde

Denna bild beskriver ett huvudflöde över hur de olika subsystemen i applikationen kommunicerar med varandra.

[[/images/flow.png|Huvudflöde]]

## Hur kommer jag igång med utvecklingsmiljön?

För att börja arbeta med applikationen lokalt på din dator går det att klona vårt git repo från Github.

```
git clone https://github.com/1dv611-meridium/1dv611-meridium.git
```

Följ sedan anvisningarna i README.md.

## Hur är applikationen uppbyggd?

### /public
I /public finns statiska filer, exempelvis bilder, stylesheets och javascript.

### /views
I /views finns handlebars-filer. Handlebars-filerna är grupperade i mappar efter vad de gör.

/views/layout/main.hbs är template-filen som används av alla sidor i applikationen.

I /views/partials finns partials-filer.

### /src/routes
I /src/routes finns de routes som finns i applikationen. De flesta routes är endast en rad som vidarebefodrar till en controller.

### /src/controllers
I controllers styrs flödet och logiken i applikationen. Exempelvis, i archivesController.js styrs logiken för arkiveringar och i scheduleController.js styrs logiken för schemaläggningar.

### /src/models
I /src/models finns de modeller som hanterar logiken i applikationen.

I archive.js finns logiken för att skapa ett arkiv i databasen.

I emailModel.js finns logik för att skicka e-post.

I httrackWrapper.js finns logiken för att skapa ett arkiv.
