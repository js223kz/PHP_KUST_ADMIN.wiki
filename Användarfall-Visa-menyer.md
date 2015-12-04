### Förkrav
Användaren ska vara inloggad.

### Primärt flöde
Användaren loggar in och kommer till en administrationssida där listan över veckomenyer visas. Finns inga veckor inlagda visas en annan text som säger att listan är tom.

### Resultat
Användaren kan nu välja att lägga till, ta bort eller redigera en meny.

### Sekundärt flöde
1. Användaren är inte inloggad och kommer till applikationes startsida.
2. Något går fel när listan ska hämtas från databasen. Felmeddelande visas.

### Tester
Applikationen är manuellt testad enligt det primära och sekundära flödet.

### Säkerhet
Innan menyn visas kontrolleras att användaren verkligen är inloggad (att användaren är autentisierad och auktoriserad).

Menyn hämtas från databasen via lagrade procedurer och parametiserade frågor. Detta för att undvika en SQL-injection.
