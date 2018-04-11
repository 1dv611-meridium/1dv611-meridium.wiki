## Test #1

| Id | Namn | Datum | Status | Åtgärd |
|----|------|-------|--------|--------|
|1|[Arkivering av url](#test-1-arkivering-av-url) |2018-04-11|Under testning|        |

---

### Test #1 Arkivering av url

> [Issue #1](https://github.com/meridium/indigo-riot/issues/1)  
> * Webbtjänst som kan göras åtkomlig internt. 
> * Ingen användarhantering. Alla som har åtkomst till tjänsten räknas som samma användare.
> * Inmatningsfält för en startpunkt för arkiveringen
> * Arkiveringen resulterar i surfbar statisk kopia av webbplatsen med tillhörande filer och bilder

> [Issue #5](https://github.com/meridium/indigo-riot/issues/5)    
> * Som användare bli notifierad när en arkivering är färdig

Webbtjänsten kan i skrivande stund nås externt på http://dv-rpi2.lnu.se:3000/ och har användarhantering.

### Instruktion
1. Besök webbtjänsten.
2. Registrera en användare eller logga in.
3. Ange en url till en webbplats som skall arkiveras i fältet _Huvuddomän_.
4. Lämna fälten _Subdomän_ och _Sidor att exkludera_ tomma, resten av inställningarna kan vara defaultvärden.
5. Fältet _E-post_ skall vara ifyllt med den e-postadressen du registrerade dig med.
6. Klicka på knappen _Arkivera_.

### Förväntat resultat
* Ett notifiering på webbplatsen som indikerar att en arkivering har startat.
* När arkiveringen är klar skall ett mail komma till den e-postadressen som var ifylld. Mailet innehåller en länk till en zip-fil som innehåller den surfbara statiska kopian.

### Faktiskt resultat

Datum: resultat