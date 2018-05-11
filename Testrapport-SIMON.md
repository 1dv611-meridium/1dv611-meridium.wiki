Tabell som sammanfattar varje testfall

| Id | Datum        | Systemversion | Test | Status |
|:--:|--------------|---------------|------|--------|
| 1.1 |10-05-2018|Release 1.2|[Test 1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1)|Godkänd|
| 1.2 |10-05-2018|Release 1.2|[Test 2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-2)|Godkänd|
| 1.3 |10-05-2018|Release 1.2|[Test 3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-3)|Godkänd|
| 1.4 |11-05-2018|Release 1.2|[Test 4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)|Inte godkänd|
| 1.5 |11-05-2018|Release 1.2|[Test 5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-5)|Inte godkänd|
| 1.6 |11-05-2018|Release 1.2|[Test 6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-6)|Godkänd|
| 1.7 |11-05-2018|Release 1.2|[Test 7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-7)|Godkänd|
| 1.8 |11-05-2018|Release 1.2|[Test 8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-8)|Godkänd|
| 1.9 |11-05-2018|Release 1.2|[Test 9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-9)|Godkänd|
| 1.10 |11-05-2018|Release 1.2|[Test 10](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-10)|Kan inte testa|
| 1.11 |11-05-2018|Release 1.2|[Test 11](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-11)|Godkänd|


---

### Testfall #1
* **Datum:** 10-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.
  * Efter att ha tryckt på 'Arkivera' blev jag redirect till startsidan, vilket kändes lite konstigt. Kanske ha redirect till '/archive' eller '/archives' istället?
  * Jag tycker mailet man får kunde ha lite mer info. Kanske en länk till '/schedules/edit/:id'?

---

### Testfall #2
* **Datum:** 10-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-2)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---

### Testfall #3
* **Datum:** 10-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-3)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---

### Testfall #4
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Icke godkänd
* **Analys:** - 
  #### Arkivering #1:
    * Huvuddomän: http://simonwebb.se
    * Subdomäner: http://monstergame.simonwebb.se
    * Sidor att exkludera: /project
    * Robots: Ja
    * Mappstruktur: 0 (standard)
    * Schemaläggning: Ingen schemaläggning
    * Resultat: Jag får mail och zip-filen fungerar och är surfbar. MEN url '/project' exkluderades inte.
  #### Arkivering #2:
    * Huvuddomän: http://simonwebb.se
    * Subdomäner: <tom>
    * Sidor att exkludera: <tom>
    * Robots: Ja
    * Mappstruktur: 1, 2, 3, 4, 5
    * Schemaläggning: Ingen schemaläggning
    * Resultat: Av samtliga arkiveringar där jag väljer en mappstruktur som inte är standard får jag en zip-fil som är tom.

---

### Testfall #5
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-5)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Icke godkänd
* **Analys:** - 
  * Efter att ha testat förhandgranskning på flera olika arkiveringar verkar det som att förhandsgranskningen inte fungerar när index-filen inte ligger i root-mappen i en preview. Exempelvis, en arkivering av sidan https://coursepress.lnu.se/kurs/mjukvaruutvecklingsprojekt-i-grupp/ ger förhandsgranskningen ett felmeddelande, går man dock till url '/archives/preview/:id/kurs/mjukvaruutvecklingsprojekt-i-grupp/' så fungerar förhandsgranskningen. Samma sak gäller förhandsgranskningar av arkiveringar som har en mappstruktur som inte lägger index i root.

---

### Testfall #6
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-6)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---

### Testfall #7
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-7)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---

### Testfall #8
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-8)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---

### Testfall #9
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-9)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---

### Testfall #10
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #10](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-10)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Kan inte testa
* **Analys:** - 

---

### Testfall #11
* **Datum:** 11-05-2018
* **Systemversion:** - Release 1.2
* **Test:** [Arkivering Test #11](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-11)
* **Beskrivning av testmiljö:**
  * Dator:
    - Modell: MacBook Pro, 2017, 13-inch
    - Processor: 2,3 GHz Intel Core i5
    - Minne: 8 GB 2133 MHz LPDDR3
    - Grafik: Intel Iris Plus Graphics 640 1536 MB
  * Operativsystem: macOS High Sierra 10.13.4
  * Webbläsare: Google Chrome Version 66.0.3359.139
* **Status:** - Godkänd
* **Analys:** - 
  * Resultatet stämmer överens med förväntat resultat.

---
