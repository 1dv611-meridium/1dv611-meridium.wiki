# Risklista för Meridium Indio Riot-projektet

## Riskspecifikationer

|ID|Risk|Beskrivning|Sannolikhet|Konsekvens|
|------|----|-------|--------|-----|
|1|Sjukdom| Sjukdomar kan förekomma inom projektgruppen som kan förhindra att man lyckas med projektets uppgifter|Hög|Låg|
|2|Datorfel|Då vi jobbar med datorer finns det en risk för att programvara krånglar eller inte funkar som det ska.|Hög|Låg|
|3|Frånvarande|Folk i projektgruppen kommer vara bortresta under vissa iterationer som kan försvåra arbetet för de andra|Hög|Medel|
|4|Kundkontakt|Kan vara miss i kommunikation mellan utvecklare och kund, eller att kunden inte svarar alls|Låg|Hög|
|5|Kravändringar|Kraven kan ändras under projektets gång|Låg|Hög|
|6|Tidsplanering|Allt från många röda dagar nu på våren till att projektet är under tidspress|Medel|Hög|
|7|Kommunikation inom projektgruppen|Då man kan lätt missuppfatta eller är missnöjd med någon annans insats etc|Låg|Hög|

//fixar inte implementationerna i tid

Spalterna "sannolikhet" och "konsekvens" i tabellerna ska berätta hur hög chans det är att risken kommer inträffa respektive hur stor konsekvens risken kommer att ge. Det finns tre alternativ låg, medel och hög. 

### ID 1: Sjukdom
* **Beskrivning:** Under de 9 veckorna projektet ligger på är det inte konstigt att någon av projektmedlemmarna blir sjuk. Därför är sannolikheten mycket hög då man inte kan styra över sjukdomar. Men det kommer även bli en låg konsekvens då det finns 1 övriga medlemmar som inte är sjuka och kan hjälpas åt.

* **Lösning:**
Ha god planering från start och kommunicera trots att en medlem inte är på plats. 

* **Status:** Pågående under hela projektet

### ID 2: Datorfel
* **Beskrivning:** Är allt från ouppdaterade paket, oinstallerade program, datorkrash, merge-konflikter, man jobbar på samma problem från olika datorer. Eftersom vi sitter 5 personer i samma projekt kan det lätt bli konflikter med uppdateringar, länkningar etc. Det händer dagligen att det kan uppstå någon konflikt så som när man ska hämta andras arbete. 

* **Lösning:**
Ha senaste version och uppdateringar på all hårdvara och meddela när man pullat eller vad som ska rensas bort när det blir merge-konflikt om man ska pusha till Github. Kommunicera vad man ska implementera och meddela när man gjort det och vad man inte ska/bör röra under den temporära processen. Om de finns nya uppdateringar bör man kolla upp om man bör ladda ner den nya versionen eller inte. 

* **Status:** Pågående under hela projektet

### ID 3: Frånvarande
* **Beskrivning:** Kan vara allt från bortrest, annat planerat, dubbelbokad till strömavbrott.

* **Lösning:**
Den i projektgruppen som ska vara frånvarande meddelar resterande i gruppen så tidigt som möjligt så de kan planera iterationerna utefter det planerar just den specifika iterationen. Grupparbetet ska inte påverkas i helhet bara för en person inte är närvarande under en iteration.

* **Status:** Pågående under hela projektet

### ID 4: Kundkontakt
* **Beskrivning:** Då det är kunden och dess kravspecifikation är det extremt viktigt att hålla god kontakt, om det är något som är oklart i kraven, om man ska göra en leverans av projektet, hur ofta, på vilket sätt, hur många fysiska träffar kommer det behövas etc.

* **Lösning:**
Ha jämn kontakt med kunden, vi har kontakt flera gånger i veckan med vår kund via vår gemensamma Slack-kanal. Vidare har vi tillsammans med Meridium bestämt fysiska träffar varannan vecka med ett demo som ska visas upp.

* **Status:** Eliminerad.

### ID 5: Kravändringar
* **Beskrivning:** Finns risk att kunden ändrar sina åsikter om vilka krav som ska uppfyllas och möjligen hur de ska uppfyllas också. Väldigt viktig då projektet jobbar emot just kravspecifikationen och om den ändras så är projektet "felaktigt" om projektgruppen inte blir informerade om detta. Därför är det viktigt att fråga kunden om det ser bra ut ex. vid leverans av demo. 

* **Lösning:**
Uppdatera kunden om projektets process rutinmässigt, varannan vecka i vårt fall. Då Meridium gjort kanban backlog med spalter såsom: Backlog --> Planned --> In Progress --> QA --> UAT --> Done flyttar vi issuesarna beroende vilken spalt den är i processen. Den här backlogen delas med Meridium och på så sätt kan de se vår process i nästan mikrosteg. Länk till backlogen: https://github.com/meridium/indigo-riot/projects/1 

* **Status:** Eliminerad.

### ID 6: Tidsplanering
* **Beskrivning:**

* **Lösning:**
Planering

* **Status:**


### ID 7: Kommunikation inom gruppen
* **Beskrivning:**

* **Lösning:**
Var öppna och ärliga så man kan hjälpas åt om någon i gruppen har problem med något

* **Status:** 

Överlag // skriv lite översiktligt 