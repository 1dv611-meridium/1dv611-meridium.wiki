**Systemversion:** Release 1.2  
**Datum:** 2018-05-14
Detta är till för att sammanställa synpunkter och eventuella fel som uppstod under de olika testomgångarna.
## Analys
1. [Test Användarhantering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-3): Test 2 och 3 borde byta plats.
2. [Test arkivering #4 Ange särskilda inställningar per arkivering](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Test-Suite-1#test-4)  
Sidor att exkludera verkar inte fungera på huvuddomäner som har en subdomän. (t.ex. _username_.github.io)  
Ibland kommer inget mail, varför?  
Ibland är zip-filen tom om man tar en annan mappstruktur än standardvalet, varför?  
Gå igenom alla igen i nästa testomgång.  
Arkivering #6: Val `robots = nej` gav en mapp med endast filen index.htm, varför?  
#### Arkivering #1:
- Huvuddomän: http://simonwebb.se
- Subdomäner: http://monstergame.simonwebb.se
- Sidor att exkludera: /project
- Robots: Ja
- Mappstruktur: 0 (standard)
- Schemaläggning: Ingen schemaläggning
- Resultat: Jag får mail och zip-filen fungerar och är surfbar. MEN url '/project' exkluderades inte.

#### Arkivering #2:
- Huvuddomän: http://simonwebb.se
- Subdomäner:
- Sidor att exkludera:
- Robots: Ja
- Mappstruktur: 1, 2, 3, 4, 5
- Schemaläggning: Ingen schemaläggning
- Resultat: Av samtliga arkiveringar där jag väljer en mappstruktur som inte är standard får jag en zip-fil som är tom.

#### Arkivering #3:
- Huvuddomän: fridamelin.github.io
- Subdomän:
- Sidor att exkludera: /ommig
- Robots: Ja
- Mappstruktur: Standard (0)
- Schemaläggning: Ingen schemaläggning
- Resultat: Jag får mejl, länken fungerar och jag kan ladda ner en zip-fil. Den är surfbar men den exkluderar INTE sidan /ommig

#### Arkivering #4:
- Huvuddomän: fridamelin.github.io
- Subdomän:
- Sidor att exkludera:
- Robots: Nej
- Mappstruktur: 1
- Schemaläggning: Varje månad
- Resultat: När jag trycker på knappen "Arkivera" får jag ett flashmeddelande som säger att arkiveringen har börjat. Dock får jag inget mejl om att någon arkivering har skett.

#### Arkivering #5:
- Huvuddomän: fridamelin.github.io
- Subdomän:
- Sidor att exkludera:
- Robots: Ja
- Mappstruktur: 2
- Schemaläggning: Ingen schemaläggning
- Resultat: Alla steg sker som förväntat, dock är zip-filen tom.

#### Arkivering #6:
- Huvuddomän: fridamelin.github.io
- Subdomän:
- Sidor att exkludera:
- Robots: Nej
- Mappstruktur: Standard (0)
- Schemaläggning: Ingen schemaläggning
- Resultat: Mappen innehåller endast en mapp med index.htm

#### Arkivering #7:
- Huvuddomän: https://rjosih.github.io/
- Subdomän: /Om
- Sidor att exkludera: https://github.com/rjosih
- Följ robots.txt och meta taggar: Standard
- Mappstruktur: Val 1 (HTML i /, bilder & övrigt i /images/
- Schemaläggning: Ingen
- Epost: rjosih@hotmail.com
- Resultat: blev att jag inte fick något mejl att min arkivering var klar. Ingenting hände.

#### Arkivering #8:
- Huvuddomän: https://rjosih.github.io/
- Subdomän: /Om
- Sidor att exkludera:
- Följ robots.txt och meta taggar: Standard
- Mappstruktur: Val 1 (HTML i /, bilder & övrigt i /images/
- Schemaläggning: Ingen
- Epost: rjosih@hotmail.com
- Resultat: Får jag ett mejl att min arkivering är klar men när jag laddar ner .zipen är mappen tom.

#### Arkivering #9:
- Huvuddomän: https://rjosih.github.io/
- Subdomän: /Om
- Sidor att exkludera:
- Följ robots.txt och meta taggar: Val 0, standard
- Mappstruktur: Val 0, standard
- Schemaläggning: Ingen
- Epost: rjosih@hotmail.com
- Resultat: fungerar det men får bara index-sidan utan CSS. De interna länkarna fungerar inte.