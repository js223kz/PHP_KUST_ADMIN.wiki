# Användarfall Lägga till meny

### Förkrav
Användaren ska vara inloggad och ha valt att lägga till en meny. En partiell vy med ett formulär visas.

### Primärt flöde
Användaren väljer ett veckonummer, med slut- och startdatum från en dropdownlist. Det går enbart att välja ett veckonummer som inte redan finns i listan över menyer. Användaren skriver sedan in veckomeny måndag till fredag och klickar på spara.

### Resultat
Menyn sparas i databasen och visas i listan. Formuläret stängs.

### Sekundärt flöde
1. Något av fälten är tomma. Felmeddelande visas.
2. Användaren klickar avbryt. Formuläret stängs.
3. Användaren klickar rensa. Formuläret rensas på innehåll och användaren kan börja om.
4. Något går fel när menyn ska sparas i databasen. Felmeddelande visas.
5. Användaren är inte inloggad eller har inget token. Felmeddelande visas.

### Tester
Applikationen är manuellt testad enligt det primära och sekundära flödet.

### Säkerhet
All input strippas på taggar.

Innan menyn kan sparas kontrolleras att användaren verkligen är inloggad (att användaren är autentisierad och auktoriserad).

Innan menyn kan sparas kontrolleras att ett token som skickas med formuläret via ett hidden field är korrekt (Synchronized token pattern). Detta för att motverka en CSRF-attack.

Menyn sparas i databasen via lagrade procedurer och parametiserade frågor. Detta för att undvika en SQL-injection.
Väl inloggad kan användaren inte backa ur det läget utan måste logga ut för att komma till startsidan.

