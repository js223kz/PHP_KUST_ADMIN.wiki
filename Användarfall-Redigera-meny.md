### Förkrav
Användaren ska vara inloggad och ha valt att redigera en meny från listan. En partiell vy med ett formulär visas.

### Primärt flöde
Användaren redigerar önskvärda fält.

### Resultat
Menyn uppdateras i databasen och visas i listan. Formuläret stängs.

### Sekundärt flöde
1. Något av fälten är tomma. Felmeddelande visas.
2. Användaren klickar avbryt. Formuläret stängs.
3. Något går fel när menyn ska uppdateras i databasen. Felmeddelande visas.
4. Användaren är inte inloggad eller har inget token. Felmeddelande visas.

### Tester
Applikationen är manuellt testad enligt det primära och sekundära flödet.

### Säkerhet
All input strippas på taggar.

Innan menyn kan uppdateras kontrolleras att användaren verkligen är inloggad (att användaren är autentisierad och auktoriserad).

Innan menyn kan uppdateras kontrolleras att ett token som skickas med formuläret via ett hidden field är korrekt (Synchronized token pattern). Detta för att motverka en CSRF-attack.

Menyn uppdateras i databasen via lagrade procedurer och parametiserade frågor. Detta för att undvika en SQL-injection.
Väl inloggad kan användaren inte backa ur det läget utan måste logga ut för att komma till startsidan.
