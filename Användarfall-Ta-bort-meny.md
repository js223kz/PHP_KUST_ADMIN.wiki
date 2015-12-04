# Användarfall Ta bort meny

### Förkrav
Användaren ska vara inloggad och ha valt att lägga radera en meny i lista. En partiell vy med ett bekräftelseformulär visas.

### Primärt flöde
Användaren väljer att radera veckomenyn.

### Resultat
Menyn raderas från databasen och användaren kommer tillbaka till listan där den raderade veckan inte längre syns.

### Sekundärt flöde
1. Användaren klickar ångra och tas tillbaka till vyn med listan.
2. Något går fel när menyn ska raderas från databasen. Felmeddelande visas.
3. Användaren är inte inloggad eller har inget token. Felmeddelande visas.

### Tester
Applikationen är manuellt testad enligt det primära och sekundära flödet.

### Säkerhet
Innan menyn kan raderas kontrolleras att användaren verkligen är inloggad (att användaren är autentisierad och auktoriserad).

Innan menyn kan raderas kontrolleras att ett token som skickas med formuläret via ett hidden field är korrekt (Synchronized token pattern). Detta för att motverka en CSRF-attack.

Menyn raderas från databasen via lagrade procedurer och parametiserade frågor. Detta för att undvika en SQL-injection.

