| Id | Namn | Beskrivning | Referens till krav | Test suit |
|:--:|------|-------------|:------------------:|:---------:|
| 1  | Arkivering | Tester kring arkivering och hantering av tidigare arkiveringar | [Krav 1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation) | [#1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1) |
| 2  | Schemaläggning | Tester kring schemaläggning av arkiveringar | [Krav 2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation) | [#2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-2) |
| 3  | Användarhantering | Tester kring registrera, logga in och andra användarspecifika uppgifter | [Krav 3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation) | [#3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3) |
| 4  | Notifikationer | Test av extern notifiering | [Krav 4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation) | [#1.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1)|
| 5  | Övrigt |             |                    |           |


## Installation och konfiguration av testmiljö

Utöver en körbar version av applikationen behövs

* [Postman](https://www.getpostman.com/) - Smidigt verktyg att göra API-frågor med möjligheten att skapa tester.
* [Skräddarsydd Postman test collection](https://github.com/1dv611-meridium/1dv611-meridium/blob/master/Arkivdium.postman_collection.json) - En kollektion av automatiska tester som kan köras igång snabbt och smidigt.  
    * Minimal konfiguration krävs - Importera, redigera kollektionens variabler och kör igång!  
    * Inbyggd användarhantering - För att göra de "inloggade" delarna krävs det att man kör testet för att logga in först.


## Strategi
* **Varje dag** testas funktionalitet som vi implementerat. Om en person gör något nytt eller ändrar tidigare funktionalitet så testas det av en kollega innan det anses klart och man kan gå vidare.  
* **Slutet av varje vecka** görs en release på GitHub och den versionen läggs upp på vår testserver. Då görs också mer övergripande tester, lokalt eller mot vår testserver.

Buggar som uppstår hamnar i _issues_ här på GitHub och kan de kopplas till tester så läggs de in i kolumnen _åtgärd_.

## Testanalys
* [Testanalys #1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Testanalys-omg%C3%A5ng-%231) 2018-05-14
* [Testanalys #2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Testanalys-omg%C3%A5ng-%232) 2018-05-21