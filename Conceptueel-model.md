## Belangrijkste concepten 

### 1. **SummerCamp (Zomerkamp)**
Een zomerkamp is een georganiseerde activiteit voor jongeren. Elk kamp heeft:
- een naam
- een locatie
- een prijs
- een omschrijving
- een type (bijv. avontuurlijk, creatief, techniek)
- een maximum aantal deelnemers

Een kamp heeft ook een lijst van activiteiten en ingeschreven deelnemers.

---

### 2. **Participant (Deelnemer)**
Een deelnemer is een kind of jongere die zich kan inschrijven voor een kamp. Elk profiel bevat:
- naam
- e-mailadres
- leeftijd
- gebruikersnaam

Een deelnemer kan aan meerdere kampen deelnemen.

---

### 3. **Registration (Inschrijving)**
De registratie is de koppeling tussen een deelnemer en een kamp. Ze bevat ook extra informatie:
- datum van inschrijving
- tijdstip van inschrijving

Dankzij deze aparte registratieklasse kunnen we opvolgen wie zich wanneer heeft ingeschreven.

---

### 4. **Activity (Activiteit)**
Elke activiteit hoort bij één specifiek zomerkamp. Een activiteit bevat:
- een naam
- een korte beschrijving

Voorbeelden zijn: boogschieten, knutselen, robotica, bosspel …

---

### 5. **UserRegister**
Deze klasse wordt gebruikt bij het registreren van een nieuwe gebruiker (ouder of kind +12). Ze bevat:
- gebruikersnaam
- wachtwoord
- naam
- leeftijd
- e-mailadres

Deze klasse wordt gebruikt bij het aanmaken van accounts, maar wordt niet opgeslagen in de database.

---

## Relaties tussen de objecten

- Een **zomerkamp** kan meerdere **activiteiten** hebben  
- Een **zomerkamp** kan meerdere **registraties** (inschrijvingen) bevatten  
- Een **deelnemer** kan zich **voor meerdere kampen** inschrijven  
- Een **registratie** verbindt **één deelnemer** met **één kamp**  
- Eén **activiteit** hoort bij precies **één kamp**

---

## Voorstelling als schema (tekstueel)

[Participant] 1 <------> * [Registration] * <------> 1 [SummerCamp] 1 <------> * [Activity]

Of in woorden:  
- Een deelnemer schrijft zich in voor kampen  
- Elke inschrijving is gelinkt aan één deelnemer en één kamp  
- Elk kamp heeft zijn eigen lijst van activiteiten

