Tabell som sammanfattar varje testfall

| Id | Datum        | Systemversion | Test | Status |
|:--:|--------------|---------------|------|--------|
|1.1|10 maj 2018|1.2|[Ange en webbadress för arkivering via ett webbgränssnitt + Notifiering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1)|Godkänd|
|1.2|10 maj 2018|1.2|[Komprimerad fil](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-2)|Godkänd|
|1.3|10 maj 2018|1.2|[Surfbar statisk kopia](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-3)|Godkänd|
|1.4|10 maj 2018|1.2|[Ange särskilda inställningar per arkivering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)|Inte godkänd|
|1.5|10 maj 2018|1.2|[Kunna förhandsgranska en arkivering direkt i tjänsten](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-5)||
|1.6|10 maj 2018|1.2|[Kunna ange flera webbplatser som skall arkiveras](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-6)||
|1.7|10 maj 2018|1.2|[Lista tidigare arkiveringar](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-7)||
|1.8|10 maj 2018|1.2|[Ladda ner tidigare arkiveringar](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-8)||
|1.9|10 maj 2018|1.2|[Som användare av tjänsten kunna radera sina tidigare arkiveringar](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-9)||
|1.10|10 maj 2018|1.2|[Verifiering av äganderätt av webbplats](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-10)|Finns ej möjlighet att testa|
|1.11|10 maj 2018|1.2|[Avancerad arkivering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-11)||

---

Utförlig beskrivning av varje testfall
### Testfall #1  
* **Datum:** 10 maj 2018
* **Systemversion:** 1.2
* **Test:** [Arkivering Test #1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1)
* **Beskrivning av testmiljö:** - Dator Dell XPS 13, Windows 10, Google Chrome
* **Status:** Godkänd
* **Analys** Systemet hade en enkel design och klara steg hur det gjordes. Systemet laddade om sidan snabbt och funktionen fungera precis som Det var lätt att veta var man skulle fylla i mejladress och URLen till vald hemsida. Förväntat resultat stämde överens med det som hände. 
---

### Testfall #2  
* **Datum:** 10 maj 2018
* **Systemversion:** 1.2
* **Test:** [Arkivering Test #2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-2)
* **Beskrivning av testmiljö:** - Dator Dell XPS 13, Windows 10, Google Chrome
* **Status:** - Godkänd
* **Analys** Gick enkelt och smidigt och resultatet blev exakt som förväntat resultat. Finns så mycket i mejlet som går att misstolka.
---

### Testfall #3 
* **Datum:** 10 maj 2018
* **Systemversion:** 1.2
* **Test:** [Arkivering Test #3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-3)
* **Beskrivning av testmiljö:** - Dator Dell XPS 13, Windows 10, Google Chrome
* **Status:** - Godkänd
* **Analys** Det förväntade resultatet och resultatet stämde överens och bestämt mappstruktur fungerade och alla lokala länkar fungerar lokalt, bilder som visas finns med på webbsidan fungerar lokalt. De externa länkarna går till externa webbsidor. Jag testade webbsidan https://rjosih.github.io/ och subdomänen https://rjosih.github.io/Om/
---

### Testfall #4 
* **Datum:** 10 maj 2018
* **Systemversion:** 1.2
* **Test:** [Arkivering Test #4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)
* **Beskrivning av testmiljö:** - Dator Dell XPS 13, Windows 10, Google Chrome
* **Status:** - Godkänd
* **Analys** Jag testade på webbsidan https://rjosih.github.io/ och exkludera https://rjosih.github.io/Om/  Resultatet resulterade i att zipen var tom när den var redo att öppnas. Valde standardinställning 2 i mappstruktur, dvs HTML i /, bilder & övrigt i /images/. Systemet var vagare här då vissa arkiveringar inte meddelades om de gick igenom eller inte. T.ex. när jag gjorde en arkivering men inget hände. 
---

### Testfall #5 
* **Datum:** 10 maj 2018
* **Systemversion:** 1.2
* **Test:** [Arkivering Test #5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-5)
* **Beskrivning av testmiljö:** - Dator Dell XPS 13, Windows 10, Google Chrome
* **Status:** - Inte godkänd
* **Analys** Jag testade på webbsidan https://rjosih.github.io/ och exkludera https://rjosih.github.io/Om/ 
---
