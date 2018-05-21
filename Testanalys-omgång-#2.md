**Systemversion:** Release 1.3  
**Datum:** 2018-05-21  
Detta är till för att sammanställa synpunkter och eventuella fel som uppstod under de olika testomgångarna.
## Analys
1. [Test Arkivering - #1 Webbadress för arkivering via ett webbgränssnitt + Notifiering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1):  Hade varit skönt att få en indikation över hur långt httrack har kommit, eller iallafall att det körs en arkivering..
2. [Test Arkivering - #4 Ange särskilda inställningar per arkivering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4): Behöver ses över
    * Inställningar 1:  
        Huvuddomän: http://flexboxfroggy.com  
        Subdomän:  
        Sidor att exkludera:  
        Robots: Ja  
        Mappstruktur: 5  
        Schemaläggning: Varje dag  
        Resultat: Arkiverningen fungerade men jag fick inte något email.  

    * Inställningar 2:  
        Huvuddomän: http://flexboxfroggy.com  
        Subdomän:  
        Sidor att exkludera:  
        Robots: Nej  
        Mappstruktur: 1  
        Schemaläggning: Varje månad  
        Resultat: Arkiverningen fungerade men jag fick inte något email.  

3. [Test Arkivering - #12 Avancerad arkivering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-12): Inget mail skickades, kan vara så att lösenordet inte hade uppdaterats på servern.
