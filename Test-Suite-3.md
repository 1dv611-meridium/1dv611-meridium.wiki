# Användarhantering
Info om kolumnerna i tabellen nedan
* Id: Testfall
* Namn: Beskrivande namn
* Krav: Spårbarhet till vilket krav detta test tillhör
* Datum: Datum då senaste testet gjordes
* Status: Status senaste gången testen kördes
* Åtgärd: Om testet ej gick igenom så skall en Issue skapas och länkas in här

|   Id  | Namn                                     | Krav                                                                                               | Datum | Status | Åtgärd |
|:-----:|------------------------------------------|----------------------------------------------------------------------------------------------------|-------|--------|--------|
|   1   | [Registrera en användare](#test-1)       | [3.5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) |       |        |        |
|   2   | [Logga ut](#test-2)                      | [3.3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) |       |        |        |
|   3   | [Logga in](#test-3)                      | [3.2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) |       |        |        |
|   4   | [Uppdatera kontoinformation](#test-5)    | [3.6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Kravspecifikation#funktionella-krav) |       |        |        |
|   5   | [Glömt lösenord funktionalitet](#test-6) |                                                                                                    |       |        |        |

---

### Test #1
**Registrera en användare**  
Skapad: 2018-05-11  
Uppdaterad: 2018-05-11  

### Förkrav
1. Ett lösenord som är minst 6 tecken långt, en stor bokstav, en liten bokstav och en siffra.

### Instruktion
1. Klicka på menyn _Registrera_.
2. Ange en e-postadress och lösenord samt konfirmera lösenordet genom att skriva det igen.
3. Klicka på knappen _Registrera_.

### Förväntat resultat
* Du blir skickad till startsidan.
* En notifikation som hälsar dig välkommen syns.
* Nya menyknappar har tillkommit, _Logga ut_ syns i menyn.

---

### Test #2
**Logga ut**  
Skapad: 2018-05-11  
Uppdaterad: 2018-05-11  

### Förkrav
1. [Användarhantering Test #1 - Registrera användare](#test-1)

### Instruktion
1. Klicka på menyn _Logga ut_.

### Förväntat resultat
* Du blir skickad till startsidan.
*  _Registrera_ och _Logga in_ syns i menyn.

---

### Test #3
**Logga in**  
Skapad: 2018-05-11  
Uppdaterad: 2018-05-11  

### Förkrav
1. [Användarhantering Test #2 - Logga ut](#test-2)

### Instruktion
1. Klicka på menyn _Logga in_.
2. Ange din e-postadress och lösenord.
3. Klicka på knappen _Logga in_.

### Förväntat resultat
* Du blir skickad till startsidan.
* En notifikation som hälsar dig välkommen syns.
* Nya menyknappar har tillkommit, _Logga ut_ syns i menyn.

---

### Test #4
**Uppdatera kontoinformation**  
Skapad: 2018-05-11  
Uppdaterad: 2018-05-11  

### Förkrav
1. [Användarhantering Test #1 - Registrera användare](#test-1)

### Instruktion
1. Klicka på menyn _Min profil_.
2. Ange ditt gamla lösenord.
3. Ange ett nytt lösenord samt konfirmera lösenordet genom att skriva det igen.
4. Klicka på _Uppdatera_.

### Förväntat resultat
* Du blir skickad till startsidan.
* En notifikation som indikerar att lösenordet har uppdaterats.

---

### Test #5
**Glömt lösenord funktionalitet**  
Skapad: 2018-05-11  
Uppdaterad: 2018-05-11  
> Man skall kunna återställa sitt lösenord genom funktionen "Glömt lösenord?"

### Förkrav
1. [Användarhantering Test #2 - Logga ut](#test-2)

### Instruktion
1. Klicka på menyn _Logga in_.
2. Klicka på länken _Glömt lösenord_.
3. Skriv in den e-postadress du registrerade dig med.
4. Klicka på knappen _Återställ lösenord_, en e-post kommer skickas till den angivna e-postadressen.
5. Klicka på länken i den mottagna e-posten.
6. Formuläret _Uppdatera lösenord_ visas.
7. Ange ett nytt lösenord samt konfirmera lösenordet genom att skriva det igen.
8. Klicka på knappen _Uppdatera_.

### Förväntat resultat
* Du blir skickad till startsidan.
* En notifikation som indikerar att lösenordet har uppdaterats.
* Du blir ej inloggad, _Logga in_ syns i menyn.

---