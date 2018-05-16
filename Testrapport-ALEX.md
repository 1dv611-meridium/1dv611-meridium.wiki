Tabell som sammanfattar varje testfall.

|          Id          | Datum      | Systemversion | Test                                                                                       | Status     |
|:--------------------:|------------|---------------|--------------------------------------------------------------------------------------------|------------|
|  [1.1](#testfall-1)  | 2018-05-16 | Release 1.3   | [Test #1.1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1)   | Godkänd    |
|  [1.2](#testfall-2)  | 2018-05-16 | Release 1.3   | [Test #1.2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-2)   | Godkänd    |
|  [1.3](#testfall-3)  | 2018-05-16 | Release 1.3   | [Test #1.3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-3)   | Godkänd    |
|  [1.4](#testfall-4)  | 2018-05-16 | Release 1.3   | [Test #1.4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)   | Ej godkänd |
|  [1.5](#testfall-5)  | 2018-05-16 | Release 1.3   | [Test #1.5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-5)   | Godkänd    |
|  [1.6](#testfall-6)  | 2018-05-16 | Release 1.3   | [Test #1.6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-6)   | Godkänd    |
|  [1.7](#testfall-7)  | 2018-05-16 | Release 1.3   | [Test #1.7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-7)   | Godkänd    |
|  [1.8](#testfall-8)  | 2018-05-16 | Release 1.3   | [Test #1.8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-8)   | Godkänd    |
|  [1.9](#testfall-9)  | 2018-05-16 | Release 1.3   | [Test #1.9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-9)   | Ej testbar |
| [1.10](#testfall-10) | 2018-05-16 | Release 1.3   | [Test #1.10](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-10) | Ej godkänd |
| [1.11](#testfall-11) | 2018-05-16 | Release 1.3   | [Test #1.11](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-11) | Ej testbar |

---
### Testfall #1
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #1](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-1)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - **URL:** _http://flexboxfroggy.com_
    - Resultatet blev som förväntat. Datumen stämde bra. Hade varit skönt att få en indikation över hur långt httrack har kommit, eller iallafall att det körs en arkivering.
---

---
### Testfall #2
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #2](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-2)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - Resultatet blev som förväntat.
---

---
### Testfall #3
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #3](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-3)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - Resultatet blev som förväntat. Hela sidan fungerade.
---

---
### Testfall #4
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #4](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Ej godkänd
* **Analys**
    * Inställningar 1:
        - Huvuddomän: _http://flexboxfroggy.com_
        - Subdomän:
        - Sidor att exkludera:
        - Robots: Ja
        - Mappstruktur: 5
        - Schemaläggning: Varje dag
        - Resultat: Arkiverningen fungerade men jag fick inte något email.

            * Inställningar 2:
        - Huvuddomän: _http://flexboxfroggy.com_
        - Subdomän:
        - Sidor att exkludera:
        - Robots: Nej
        - Mappstruktur: 1
        - Schemaläggning: Varje månad
        - Resultat: Arkiverningen fungerade men jag fick inte något email.
---

---
### Testfall #5
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #5](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-5)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - Resultatet blev som förväntat.
---

---
### Testfall #6
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #6](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-6)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - Resultatet blev över förväntan. Hela spelet fungerade.
---

---
### Testfall #7
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #7](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-7)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - Resultatet blev som förväntat. Hela sidan fungerade.
---

---
### Testfall #8
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #8](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-8)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Godkänd
* **Analys**
    - Resultatet blev som förväntat.
---

---
### Testfall #9
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #9](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-9)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Ej testbar
* **Analys**
---

---
### Testfall #10
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #10](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-10)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Ej godkänd
* **Analys**
    - **Kommando 1:** _http://flexboxfroggy.com -s0 -N0 -A100000000000 -%c10 -C0 -f2 -q_
        - Schemaläggning: Ingen
        - Resultat: Inställningen sparades men ingen arkiverning skapades och jag fick inte något email.

    - **Kommando 2:** _http://flexboxfroggy.com -* +*.html +*.css +*.js "+*.jpg*[<150]" "+*.png*[<150]"_
        - Schemaläggning: Ingen
        - Resultat: Inställningen sparades men ingen arkiverning skapades och jag fick inte något email.
---

---
### Testfall #11
* **Datum:** 2018-05-16
* **Systemversion:** Release 1.3
* **Test:** [Arkivering Test #11](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-11)
* **Beskrivning av testmiljö:**
    - Dator: Sony Vaio Pro 13"
    - OS: Ubuntu 18.04 LTS x64
    - Webbläsare: Google Chrome v. 66.0.3359.139 x64
* **Status:** Ej testbar
* **Analys**
    - Ingen arkivering fanns tillgänglig.
---