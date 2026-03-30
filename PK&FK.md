Klasse
├── PK: KlassenNr
└── (keine FK)

Teilnehmer
├── PK: TeilnehmerNr
└── FK: KlassenNr → Klasse.KlassenNr

Lehrer
├── PK: PersonalNr
└── (keine FK)

Kurs
├── PK: KursNr
└── FK: PersonalNr → Lehrer.PersonalNr

Kursbelegung
├── PK: (TeilnehmerNr, KursNr, Zeitpunkt)
├── FK: TeilnehmerNr → Teilnehmer.TeilnehmerNr
└── FK: KursNr → Kurs.KursNr

Klasse ↔ Teilnehmer: 1:n-Beziehung (eine Klasse hat mehrere Teilnehmer)
Lehrer ↔ Kurs: 1:n-Beziehung (ein Lehrer hält mehrere Kurse)
Teilnehmer ↔ Kurs: n:m-Beziehung über die Junktortabelle Kursbelegung
Zeitpunkt als Teil des PK: Ermöglicht, dass ein Teilnehmer denselben Kurs mehrfach belegt (zu verschiedenen Zeitpunkten)