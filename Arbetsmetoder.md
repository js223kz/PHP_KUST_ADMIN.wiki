### Arbetsmetod
Jag har delat upp applikationen i två domänmodeller, en logindomän och en administrationsdomän. Arbetet utfördes iterativt, men separata från varandra. Jag började med logindomänen för att sedan bygga på administrationsdomänen. Tanken är att när jag utökar applikationen lägga administrationsdelen för olika kunder i olika domänermodeller. Jag delade upp applikationen i användarfall och skissade på krav för respektive fall. Läs mer om detta under respektive användarfall.

### Tekniker
Enligt kravspecifikation har jag uteslutande arbetat i php. För lagring av persistent data använder jag MySql.

### Säkerhet
Se respektive användarfall.

### Positivt
Jag tyckte jag fick till arbetsgången väldigt bra. Först skissade jag upp allt med papper och penna och specificerade användarfallen i grova drag. Sen skrev jag koden för flödet genom applikationen och bygggde på den mer och mer specifikt allt eftersom och uppdaterade kraven i användarfallen efter hand som det dök upp nya frågeställningar. Absolut sist la jag på css. Jag är också nöjd med hur jag har hanterat potentiella säkerhetsrisker. Se mer under varje användarfall.

### Negativt
Jag tycker det känns omständligt att hantera html-koden som stringar. Det kommer bli en mardröm att underhålla. Jag får lära mig ett bättre sätt att göra det på. Skulle också testat att deploya tidigare och inte förlitat mig på att jag fått det att fungera förut. Nu var det anslutningen till databasen som blev väldigt instabil så det fick jag strukturera om i efterhand. Jag hade också gärna provat på att skriva enhetstester med Php-unit, men denna gång prioriterade jag att lära mig lagdrade procedurer istället.

### Kodkvalitet
Jag har verkligen försökt att ha beskrivande variabelnamn, ibland tycker jag att de blev för långa, men bestämde mig för att prioritera förståelsen. Det sista jag gjorde var att plocka bort död kod, samla upprepad kod i hjälpklasser som DatabaseConnection och SecurityToken. Jag är inte helt nöjd med min html-kod som blir alldeles för bred, men det såg bara rörigare ut om jag delade upp den på flera rader.

### Registrera användare
Det finns en mapp i applikationen som är oanvänd i nuläget. Den heter register och ligger kvar för att jag tänker mig bygga ut applikationen med en admindel enbart för mig. Där jag kan lägga upp användare och dylikt.





