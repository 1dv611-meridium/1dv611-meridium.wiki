## Test Suite 1
Baskrav Arkivering

Info kolumnerna
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes
* Åtgärd: Om testet ej gick igenom så skall en Issue skapas och länkas in här

| Id | Namn |Krav| Datum | Status | Åtgärd |
|----|------|----|-------|--------|--------|
| 1  |[Arkiveringen resulterar i en komprimerad fil](#test-1)|[1.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation)|       |        |        |
|    |      |    |       |        |        |
|    |      |    |       |        |        |

---


### Test #1 
**Arkiveringen resulterar i en komprimerad fil**
> Göra en arkivering, filen blir nedladdningsbar via en länk som skickas via e-post samt via en lista på hemsidan. 

* [Eventuell länk till Postman-test]()

`Eventuell data som behövs i testet`
### Förkrav
1. Besök webbtjänsten.
2. Registrera en användare eller logga in.


### Instruktion
1. Ange en url till en webbplats som skall arkiveras i fältet Huvuddomän.
2. Lämna fälten Subdomän och Sidor att exkludera tomma, resten av inställningarna kan vara defaultvärden.
3. Fältet E-post skall vara ifyllt med den e-postadressen du registrerade dig med.
4. Klicka på knappen Arkivera.


### Förväntat resultat
* Efter ett par minuter skall en e-post ha skickats med en fungerande nedladdninslänk.
* Vid omladdning av sidan skall en fil visas i listan "Dina 10 senaste arkiveringar".

### Faktiskt resultat

--