### Activity Diagram 1 – Inschrijven in kamp

Deze flow toont hoe een ingelogde gebruiker zich kan inschrijven op een kamp, directe bevestiging krijgt, en de inschrijving nadien kan terugvinden onder "Mijn kampen".

`Start`

`↓`

`Gebruiker bekijkt lijst van kampen`

`↓`

`Klik op "Bekijk kampdetails"`

`↓`

`[Is gebruiker ingelogd?]`

`├── Nee → inschrijfknop niet zichtbaar`

    `↓`

    `Gebruiker klikt op "Inloggen"`

    `↓`

    `Klik op "Nog geen account? → Registreren"`

    `↓`

    `Gebruiker vult registratiegegevens in`

    `↓`

    `[Zijn gegevens correct en geldig?]`

    `├── Nee → blijft op formulier`

    `└── Ja → Account wordt aangemaakt`

      `↓`

      `Toont bevestiging op homepage`

      `↓`

      `Gebruiker logt in`

      `↓`

      `Navigeer opnieuw naar kampdetails`

      `↓`

      `Inschrijfknop is nu zichtbaar`

`└── Ja → Inschrijfknop zichtbaar`

`↓`

`Klik op "Inschrijven"`

`↓`

`Inschrijving wordt opgeslagen`

`↓`

`Toon knop "Uitschrijven"`

`↓`

`Gebruiker opent "Mijn kampen"`

`↓`

`Toont lijst met eigen inschrijvingen`

`↓`

`Einde`


> Geen formulier nodig — één klik volstaat.  
> Visuele feedback = knop "Uitschrijven"  
> Gebruiker kan inschrijving controleren via "Mijn kampen".
