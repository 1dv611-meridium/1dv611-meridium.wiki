### **Funktionella krav**

| [Baskrav](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Visionsdokument#baskrav)      | Baskrav | ID  | Prio  | Status      | Beroenden                    | Test case |
|-------------------------------------------------------------------------------------------------|---------|-----|-------|-------------|------------------------------|----|
| **Arkivering**                                                                                  |         | 1   |       |             |                              |
| Arkiveringen resulterar i en komprimerad fil                                                    | 1       | 1.1 | Hög   | Klart       | 1.2, 1.8, 1.9, 3.2           |
| Arkiveringen resulterar i surfbar statisk kopia av webbplatsen med tillhörande filer och bilder | 1       | 1.2 | Hög   | Klart       | 1.8, 1.9, 3.2                |
| Som användare av tjänsten kunna ange särskilda inställningar per arkivering                     | 1       | 1.3 | Hög   | Påbörjad    | 1.8, 1.9, 3.2                |
| Som användare av tjänsten kunna förhandsgranska en arkivering direkt i tjänsten                 | 1       | 1.4 | Låg   |  Påbörjad | 1.1, 1.2, 3.2                |
| Som användare av tjänsten kunna ladda hem tidigare arkiveringar                                 | 1       | 1.5 | Hög   | Påbörjad    | 1.1, 1.2, 3.2                |
| Som användare av tjänsten kunna lägga till flera webbplatser som ska arkiveras                  | 1       | 1.6 | Medel | Påbörjad    | 1.3, 1.8, 1.9, 3.2           |
| Som användare av tjänsten kunna radera tidigare arkiveringar                                    | 1       | 1.7 | Medel | Klart       | 3.2                          |
| Som användare av tjänsten kunna via ett webbgränssnitt ange en URL som ska arkiveras            | 1       | 1.8 | Hög   | Klart       | 3.2                          |
|                                                                                                 |         |     |       |             |                              |
| **Schemaläggning**                                                                              |         | 2   |       |             |                              |
| Som användare av tjänsten kunna schemalägga sina arkiveringar                                   | 2       | 2.1 | Hög   | Ej påbörjad | 1.3, 1.8, 1.9, 3.2           |
|                                                                                                 |         |     |       |             |                              |
| **Notifikationer**                                                                              |         | 4   |       |             |                              |
| Som användare bli notifierad via email när en arkivering är färdig                              | 4       | 4.1 | Medel | Klart       | 1.1, 1.2, 1.3, 1.8, 1.9, 3.2 |
|                                                                                                 |         |     |       |             |                              |
| **Övrigt**                                                                                      |         | 5   |       |             |                              |
| Som ägare av tjänsten kunna sätta upp olika "payment"-plans med olika features                  | -       | 5.1 | Låg   | Ej påbörjad | 3.2                          |


### **Kvalitétskrav**
**Säkerhet**

| [Baskrav](https://github.com/1dv611-meridium/1dv611-meridium/wiki/Visionsdokument#baskrav)      | Baskrav | ID  | Prio  | Status      | Beroenden                    | Test case |
|-------------------------------------------------------------------------------------------------|---------|-----|-------|-------------|------------------------------|----|
| **Användarhantering**                                                                           |         | 3   |       |             |                              |
| Endast autentiserade användare ska ha åtkomst till sina egna arkiveringar inkl. historik        | 3       | 3.1 | Medel | Ej påbörjad | 3.2                          |
| Möjlighet att logga in en användare                                                             | 3       | 3.2 | Medel | Påbörjad    |                              |
| Möjlighet att logga ut en användare                                                             | 3       | 3.3 | Låg   | Klart | 3.2                          |
| Möjlighet att radera en användare                                                               | 3       | 3.4 | Låg   | Ej påbörjad | 3.2                          |
| Möjlighet att skapa en användare                                                                | 3       | 3.5 | Medel | Klart    |                              |
| Möjlighet att uppdatera kontoinformation                                                        | 3       | 3.6 | Låg   | Klart | 3.2                          |
|                                                                                                 |         |     |       |             |                              |
| **Arkivering**                                                                           |         | 3   |       |             |                              |
| Verifiering av äganderätt av webbplats                                                          | 1       | 1.9 | Låg   | Ej påbörjad | 1.8, 3.2                     |
