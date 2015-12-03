# Användarfall logga in

### Förkrav
Användaren ska ha ett användarnamn och lösenord skapat av admin (mig). Finns en mapp i projektet som heter Registrera. Jag skapade det enbart för att lägga upp nya användare och testa den lagrade proceduren. Inget som jag egentligen tänkt ska ingå i projektet utan en del av applikationen jag senare vill bygga ut för mig som utvecklare.

### Primärt flöde
Användaren skriver in användarnamn och lösenord. Autentisieras som behörig och kommer auktoriserade funktioner.

### Resultat
Användaren är inloggad, kan se en lista över sina veckomenyer (om det finns några) och komma åt funktioner som att lägga till meny, radera, meny, redigera meny.

### Sekundärt flöde
1. Fältet för användarnamn och lösenord är tomt – Felmeddelande
2. Fältet för användarnamn är tomt, lösenord ifyllt – Felmeddelande
3. Fältet för användarnamn är ifyllt, lösenord tomt – Felmeddelande, ifyllt användarnamn är kvar i fältet.
4. Båda fälten ifyllda, men kan inte autentiseras mot databasen. Allmänt felmeddelande om att antingen användarnamn eller lösenord är fel.

### Tester
Applikationen är manuellt testad enligt det primära och sekundära flödet.

### Säkerhet
All input strippas på taggar.

Alla lösenord sparas i databasen hashade och saltade med de inbyggda funktioner som finns i Php.

Autentisiering mot databas sker via lagrade procedurer och parametiserade frågor.

Lösenordet hashas och saltas serverside och verifieras innan session sätts att användaren är inloggad.

Väl inloggad kan användaren inte backa ur det läget utan måste logga ut för att komma till startsidan.



