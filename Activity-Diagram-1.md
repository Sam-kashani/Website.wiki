### Activity Diagram 1 – Inschrijven in kamp

Deze flow toont hoe een ingelogde gebruiker zich kan inschrijven op een kamp, directe bevestiging krijgt, en de inschrijving nadien kan terugvinden onder "Mijn kampen".

````Start````

````↓````

````Gebruiker bekijkt lijst van kampen````

````↓````

````Klik op "Bekijk kampdetails"````

````↓````

````[Is gebruiker ingelogd?]````

````├── Nee → inschrijfknop niet zichtbaar````

````└── Ja → toon knop "Inschrijven"````

````↓````

````Klik op "Inschrijven"````

````↓````

````Inschrijving wordt opgeslagen````

````↓````

````Toon knop "Uitschrijven"````

````↓````

````Gebruiker opent "Mijn kampen"````

````↓````

````Toont lijst met eigen inschrijvingen````

````↓````

````Einde````

> Geen formulier nodig — één klik volstaat.  
> Visuele feedback = knop "Uitschrijven"  
> Gebruiker kan inschrijving controleren via "Mijn kampen".
