# Risklista för Meridium Indigo Riot-projektet

## Inledning 

Överlag så går många risker hand-i-hand. Om man reser bort måste man meddela det till de andra medlemmarna och måste planera och samarbeta efter det. Nyckelord för att eliminera de mest risker med de mest allvarliga konsekvenser är: kommunikation och planering. Samma gäller med prioriterings-spalten. 


## Riskspecifikationer

Spalterna sannolikhet, konsekvens och prioritet berättar hur hög chans det är att risken kommer inträffa, hur stor konsekvens risken kommer att ge samt hur mycket det ska prioriteras. Det finns fem alternativ (1-5) där 1 är lägst och 5 är högst. Prioritetsspalten är ett resultat av sannolikhet och konsekvens. Prioritet = Sannolikhet och Konsekvens

|ID|Risk|Beskrivning|Sannolikhet|Konsekvens|Prioritet|
|------|----|-------|--------|-----|----|
|1|Sjukdom| Sjukdomar kan förekomma inom projektgruppen som kan förhindra att man lyckas med projektets uppgifter|5|1|2|
|2|Datorfel|Då vi jobbar med datorer finns det en risk för att programvara krånglar eller inte funkar som det ska.|5|3|4|
|3|Frånvarande|Folk i projektgruppen kommer vara bortresta under vissa iterationer som kan försvåra arbetet för de andra|5|3|4|
|4|Kundkontakt|Kan vara miss i kommunikation mellan utvecklare och kund, eller att kunden inte svarar alls|1|5|5|
|5|Kravändringar|Kraven kan ändras under projektets gång|2|5|5|
|6|Tidsplanering|Allt från många röda dagar nu på våren till att projektet är under tidspress|5|2|3|
|7|Kommunikation inom projektgruppen|Då man kan lätt missuppfatta eller är missnöjd med någon annans insats etc|3|5|5|
|8|Deadline|Inte fixa implementationerna i tid|1|4|4|

## Tekniska riskspecifikationer
|ID|Risk|Beskrivning|Sannolikhet|Konsekvens|Prioritet|
|------|----|-------|--------|-----|----|
|9|Npm-paket| Npm-paket vi inte har full koll över|1|5|5|
|9.1|HTTrack| Ett npm-paket vi inte har full koll över|1|5|5|
|9.2|Nodeschedule| Ett npm-paket vi inte har full koll över|1|5|5|
|9.3|Nodemailer| Ett npm-paket vi inte har full koll över|1|5|5|


### ID 1: Sjukdom
* **Beskrivning:** Under de 9 veckorna projektet ligger på är det inte konstigt att någon av projektmedlemmarna blir sjuk. Därför är sannolikheten mycket hög då man inte kan styra över sjukdomar. Men det kommer även bli en låg konsekvens då det finns 1 övriga medlemmar som inte är sjuka och kan hjälpas åt.

* **Lösning:**
Ha god planering från start och kommunicera trots att en medlem inte är på plats. För att webbtjänsten ska funka när vi levererar slutprodukt måste man ha kontroll över npm-paketen därav 1 för sannolikhet.

* **Bevakningsstrategi/ansvarig:** Den ansvariga är projektledaren i samtycke med resterande gruppmedlemmar. Det är dennes ansvar att se till att alla har uppgifter trots att man inte är fysiskt på plats. 

* **Status:** Pågående under hela projektet


### ID 2: Datorfel
* **Beskrivning:** Är allt från ouppdaterade paket, oinstallerade program, datorkrash, merge-konflikter, man jobbar på samma problem från olika datorer. Eftersom vi sitter 5 personer i samma projekt kan det lätt bli konflikter med uppdateringar, länkningar etc. Det händer dagligen att det kan uppstå någon konflikt så som när man ska hämta andras arbete. 

* **Lösning:**
Ha senaste version och uppdateringar på all hårdvara och meddela när man pullat eller vad som ska rensas bort när det blir merge-konflikt om man ska pusha till Github. Kommunicera vad man ska implementera och meddela när man gjort det och vad man inte ska/bör röra under den temporära processen. Om de finns nya uppdateringar bör man kolla upp om man bör ladda ner den nya versionen eller inte. 

* **Bevakningsstrategi/ansvarig:** Alla i gruppens uppgift vi alla har individuella datorer och eget ansvar att utrustningen fungerar. 

* **Status:** Pågående under hela projektet

### ID 3: Frånvarande
* **Beskrivning:** Kan vara allt från bortrest, annat planerat, dubbelbokad till strömavbrott.

* **Lösning:**
Den i projektgruppen som ska vara frånvarande meddelar resterande i gruppen så tidigt som möjligt så de kan planera iterationerna utefter det planerar just den specifika iterationen. Grupparbetet ska inte påverkas i helhet bara för en person inte är närvarande under en iteration.

* **Bevakningsstrategi/ansvarig:** Den ansvariga är projektledaren i samtycke med resterande gruppmedlemmar. Det är dennes ansvar att se till att alla har uppgifter trots att man inte är fysiskt på plats. 

* **Status:** Pågående under hela projektet

### ID 4: Kundkontakt
* **Beskrivning:** Då det är kunden och dess kravspecifikation är det extremt viktigt att hålla god kontakt, om det är något som är oklart i kraven, om man ska göra en leverans av projektet, hur ofta, på vilket sätt, hur många fysiska träffar kommer det behövas etc.

* **Lösning:**
Ha jämn kontakt med kunden, vi har kontakt flera gånger i veckan med vår kund via vår gemensamma Slack-kanal. Vidare har vi tillsammans med Meridium bestämt fysiska träffar varannan vecka med ett demo som ska visas upp. Det bästa med Meridium är att de vill att vi lyckas, så vi kan så mycket hjälp som vi vill dvs. en kund som möts halvvägs och satsar på vårt projekt. 

* **Bevakningsstrategi/ansvarig:** Kundansvariga i samtycke med resterande grupp, bevakningsstrategi är allt alla kollar i den gemensamma slackkanalen där all kommunikation sker utöver kundmötena. 

* **Status:** Eliminerad.

### ID 5: Kravändringar
* **Beskrivning:** Finns risk att kunden ändrar sina åsikter om vilka krav som ska uppfyllas och möjligen hur de ska uppfyllas också. Väldigt viktig då projektet jobbar emot just kravspecifikationen och om den ändras så är projektet "felaktigt" om projektgruppen inte blir informerade om detta. Därför är det viktigt att fråga kunden om det ser bra ut ex. vid leverans av demo. 

* **Lösning:**
Uppdatera kunden om projektets process rutinmässigt, varannan vecka i vårt fall. Då Meridium gjort kanban backlog med spalter såsom: Backlog --> Planned --> In Progress --> QA --> UAT --> Done flyttar vi issuesarna beroende vilken spalt den är i processen. Den här backlogen delas med Meridium och på så sätt kan de se vår process i nästan mikrosteg. Länk till backlogen: https://github.com/meridium/indigo-riot/projects/1 

* **Bevakningsstrategi/ansvarig:** Kundansvariga i samtycke med resterande grupp, bevakningsstrategi är att kontrollera så kunden är nöjd med kraven vid varje leverans. 

* **Status:** Eliminerad.

### ID 6: Tidsplanering
* **Beskrivning:** Då det är ett kort men intensivt projekt spelar tiden en ganska stor roll. Utöver att det är "ont" om tid är det mycket som händer då projektet utspelar sig mars - juni, många röda dagar såsom Kristi Himmelsfärd, Valborg, påsk etc. Vår projektgrupp jobbar tre dagar i veckan och om en dag försvinner pga. en röd dag går plötsligt 33% av den iterationens arbetskapacitet bort. Vilket i slutet är väldigt mycket eftersom det är många röda dagar på våren.

* **Lösning:**
Planering, man vet vilka datum det är röda dagar. Därför har vi tillsammans planerat hur vi ska hantera den förlorade arbetstiden. Ett alternativ som vi testat är att byta dagar, till exempel om det är en röd dag på måndag tar arbetar vi tisdag, onsdag, torsdag som en arbetsvecka istället för måndag, onsdag, torsdag.

* **Bevakningsstrategi/ansvarig:** Kundansvariga i samtycke med resterande grupp, bevakningsstrategi är att kontrollera så kunden är nöjd med kraven vid varje leverans. 

* **Status:** Eliminerad.


### ID 7: Kommunikation inom gruppen
* **Beskrivning:** Kanske en av de viktigaste faktorerna i ett projektarbete. Hela projektet påverkas av den interna kommunikationen. Om det är bra mellan medlemmarna blir det ett resultatet bra och tvärtom. 

* **Lösning:**
Var öppna och ärliga så man kan hjälpas åt om någon i gruppen har problem med något. Om det är något som behöver eller kan förbättras, så berättar man det. Då vi i gruppen känt varandra och gått i samma klass i knappt 2 år och nästan träffats varje dag. På så sätt hoppar vi enkelt över FIRO-modellens alla faser. http://coursepress.lnu.se/kurs/mjukvaruutvecklingsprojekt-i-grupp/projektet/gruppdynamik/ Teoretiskt om vi inte skulle känt varandra men framförallt om det skulle vara ett riktigt projekt är ett alternativ att ha "konfliktkontrakt". Dvs. alla projektmedlemmar skriver på ett avtal som inkluderar uppförande, planerade träffar, komma i tid, kommunikation etc. 

* **Bevakningsstrategi/ansvarig:** Alla medlemmar i gruppen är ansvariga för att informera vad som har gjorts, inte gjorts, åsikter, hinder, ändringar etc. Då vi oftast sitter på samma plats kan man enkelt fråga, prata om vad som gjorts och bör göras. De dagliga mötena är där de mest tas upp. 

* **Status:** Pågående under hela projektet

### ID 8: Deadline
* **Beskrivning:** Att gruppen inte kommer hinna leverera en webbtjänst som uppfyller alla krav i kravspecifikation och backlog.

* **Lösning:** Då gruppen jobbat på bra och hunnit en hel del betyder inte att vi kan gå hem bara för att man är klar just den här iterationen. Utan vi sitter som bestämt måndag, onsdag och torsdag 09-16 om inget annat sagts. Det är bättre att jobba på och i slutet få lite ledig tid än att skjuta på det och inse att slutleverans och rapport tog 10gr längre än väntat. 

* **Bevakningsstrategi/ansvarig:** Projektledaren tillsammans med gruppen. Projektledarens ansvar att leda projektet och få det i mål i tid.

* **Status:** Pågående under hela projektet.

### ID 9: Npm-paket
* **Beskrivning:** Npm-paket är något vi laddar ner som hjälper oss men som vi inte har 100% kontroll över. Därför kan det uppstå hinder då paketet inte beter sig som gruppen tänkt. Eller gör paketet det som gruppen tänkt men blockerar en annan funktionalitet. Om det uppstår problem med ett npm-paket vet man ofta inte exakt vad som är fel då man får funktionaliteten i ett paket. Vi har använt 27st npm-paket.

* **Lösning:** Eliminera baskraven så tidigt som möjligt i arbetet (där npm-paketen ingår). 

* **Bevakningsstrategi/ansvarig:** Personerna som jobbar med specifikt det baskravet. Vilka som jobbat med det baskravet kan man enkelt spåra här https://docs.google.com/spreadsheets/d/1H1YKhLxj5XZepDuEH8kkWQ6XMUGZhQgbUEnNjU_mhvE/edit#gid=775251642 

* **Status:** Pågående under hela projektet.

### ID 9.1: HTTrack
* **Beskrivning:** Ett av de största riskerna i projektet. HTTrack byggs vår webbtjänst runt om. Det är det paketet som arkiverar. Vårt baskrav 1 handlar just om HTTrack och dess funktionalitet. Det mesta av hindret är överkommet men det är några saker som inte är eliminerad än.  

* **Lösning:** Eliminera baskravet så tidigt som möjligt i arbetet (där npm-paketet ingår). 

* **Bevakningsstrategi/ansvarig:** Personerna som jobbar med specifikt det baskravet. Vilka som jobbat med det baskravet kan man enkelt spåra här https://docs.google.com/spreadsheets/d/1H1YKhLxj5XZepDuEH8kkWQ6XMUGZhQgbUEnNjU_mhvE/edit#gid=775251642 

* **Status:** Pågående.

### ID 9.2: Nodeschedule
* **Beskrivning:** Ett av de största riskerna i projektet. Baskrav 2 är att kunna schemalägga arkiveringar. Nodeschedule är ett npm-paket som ser till att schemalägga arkiveringen vid begäran. 

* **Lösning:** Eliminera baskravet så tidigt som möjligt i arbetet (där npm-paketet ingår). 

* **Bevakningsstrategi/ansvarig:** Personerna som jobbar med specifikt det baskravet. Vilka som jobbat med det baskravet kan man enkelt spåra här https://docs.google.com/spreadsheets/d/1H1YKhLxj5XZepDuEH8kkWQ6XMUGZhQgbUEnNjU_mhvE/edit#gid=775251642 

* **Status:** Eliminerad.

### ID 9.3: Nodemailer
* **Beskrivning:** Ett av de största riskerna i projektet. När en arkivering skett ska ett mejl från servern skickas för att informera användaren. Nodemailer löser den funktionaliteten men som tidigare nämnt, ett npm-paket vi ej kan ha full kontroll över. 

* **Lösning:** Eliminera baskravet så tidigt som möjligt i arbetet (där npm-paketet ingår). 

* **Bevakningsstrategi/ansvarig:** Personerna som jobbar med specifikt det baskravet. Vilka som jobbat med det baskravet kan man enkelt spåra här https://docs.google.com/spreadsheets/d/1H1YKhLxj5XZepDuEH8kkWQ6XMUGZhQgbUEnNjU_mhvE/edit#gid=775251642 

* **Status:** Eliminerad.



