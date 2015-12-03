# Kust Admin Interface

### Vision
Jag hade tänkt göra ett enkelt Cms för en kund jag tidigare gjort en app till. Kunden som driver en café- och lunchrestaurang behöver själv kunna uppdatera dagens rätt. Applikationen ska ha CRUD-funktionalitet, vara enkel att använda och avskalad. Inget nice to have utan bara need to have.

### Bakgrund
Som nämnt tidigare har jag gjort en iOS/Androidapp till kunden. Jag gjorde det som en del av ett examensarbete och det finns en hel del förbättringspunkter både vad gäller upplägget och kvalitet på kod, något jag hade tänkt ta tag i till våren. Som det fungerar nu läses menyerna in via en JSON-fil och det är jag som uppdaterar den. Min kund har inte speciellt bra framförhållning och det blir oftast uppdateringar i sista minuten eller till och med efter sista inlagda veckan. Dessutom har han en hemsida (inte mitt ansvarsområde) och som det är idag läses menyerna in från två olika källor. Önskvärt är att menyn administreras på ett ställe och sedan kan de olika applikationerna hämta data därifrån. När jag ändå ska uppdatera apparna vill jag byta datakälla från JSON till databas. Sammanfattningsvis vill både jag och kund att han ska kunna sköta administrationen själv.

### Från JSON till databas
Nu är det inga stora mängder data som ska hanteras, men om jag ändå ska uppdatera apparna tänker jag göra om, göra rätt och använda databas istället. Underhållet blir lättare och kontroll av indata bättre. Dessutom tänkte jag använda lagrade procedurer för ökad säkerhet och för att andra applikationer än de jag ansvarar för ska kunna använda samma källa.

### Funktionalitet
Applikationen ska ha grundläggande CRUD-funktionalitet.

Användaren ska kunna:
Logga in/Logga ut
Lägga till en ny veckomeny
Ta bort en veckomeny
Redigera en veckomeny
Se en lista på alla veckomenyer
 
### Avgränsningar
Under denna projekttid kommer jag prioritera ner utseendet. Designen ska vara ok, men inte mer. Jag är vare sig bra på design eller css och vill inte använda för mycket av min projekttid till det. I framtiden vill jag även kunna bygga ut applikationen så kunden även kan uppdatera cafémenyn, sina event och bildgalleriet i samma CMS.

### Tekniker
Php,
MySQL och lagrade procedurer
Digital Ocean webbserver

