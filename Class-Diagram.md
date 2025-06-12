<img width="529" alt="Screenshot 2025-06-12 at 9 21 30 PM" src="https://github.com/user-attachments/assets/285f483e-8221-4b46-83fd-3010368fb4fe" />


## 📘 Klassen

### Participant
- id: Integer
- name: String
- email: String
- age: int
- username: String
- camps: Set<SummerCamp>  → @ManyToMany

### SummerCamp
- id: Integer
- name: String
- location: String
- maxParticipants: int
- price: double
- description: String
- type: String
- participants: Set<Participant> → @ManyToMany(mappedBy)

### Registration
- id: Integer
- registrationDate: LocalDate
- registrationTime: LocalTime
- participant: Participant → @ManyToOne
- camp: SummerCamp → @ManyToOne

### Activity
- id: Integer
- name: String
- description: String
- summerCampId: Integer 

### UserRegister 

- username: String
- password: String
- name: String
- email: String
- age: Integer

## Relaties

- **Participant ↔ SummerCamp**: Many-to-Many * ↔ 0..*
- **Registration → Participant**: Many-to-One * ↔ 1
- **Registration → SummerCamp**: Many-to-One * ↔ 1
- **SummerCamp → Activity**: 1-N relatie via summerCampId 1 ↔ *


