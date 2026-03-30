┌─────────────┐
│   Klasse    │
├─────────────┤
│ KlassenNr PK│
│ Bezeichnung │
│ Schuljahr   │
└──────┬──────┘
│
│ 1:n
│
┌──────▼──────────────┐
│   Teilnehmer        │
├─────────────────────┤
│ TeilnehmerNr PK     │
│ Vorname             │
│ Nachname            │
│ E-Mail              │
│ KlassenNr FK        │
└──────┬──────────────┘
│
│ n:m (mit Zeitpunkt)
│
┌──────▼──────────────┐         ┌─────────────┐
│  Kursbelegung       │◄────────│   Kurs      │
├─────────────────────┤         ├─────────────┤
│ TeilnehmerNr PK,FK  │         │ KursNr PK   │
│ KursNr PK,FK        │         │ Titel       │
│ Zeitpunkt PK        │         │ Dauer       │
└─────────────────────┘         │ PersonalNr FK
└──────▲──────┘
│
│ 1:n
│
┌──────┴──────┐
│   Lehrer    │
├─────────────┤
│ PersonalNr PK
│ Name        │
│ Fachgebiet  │
└─────────────┘