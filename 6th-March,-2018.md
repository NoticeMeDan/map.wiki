Agenda:
1. Minimumskrav
2. Arkitektur
3. Spørgsmål til Tobias


Påskeferie:
- Lige pt. er vi friske på at arbejde i ferien.

1. MINIMUMSKRAV
- Vi vil prøve at implementere 2 ekstensions udover kerne requirements.

- POI: Save it as objects → save in bytecode
  1) Klik på kort → klik 'add' → giv favoritnavn (ellers default addresse)

- RUTEPLANLÆGNING:
- 1) Klik 'rute' icon'
- 2) To inputfelter dukker frem
- 3) Vælg type af ruteplanlægning

- Rute: (Walk fra google maps) 
- Walk: 5km/t
- Bicycle: 12km/t
- Adjustable (maybe)

- Overordnet arkitektur: MVVM.

- Extra features:
  - Bruger specifik POI
  - Zoom med firkant
  - Søge på navn af POI (fx Cafe eller Biografsystem)

- Udviklingsmetode:
  - Scrumlight (scrum som inspiration)
  
Mathias model:
  - Specificering af arbejdsopgave → uddelegering → programmering → feedback (code review/TA respons) → rapport → ...

- Rapport:
  - Skrive i latex
  - Bruge Github
  - Man skal nævne til andre at man er igang med at skrive et afsnit.

- Code stil:
  - Vi vil så vidt muligt følge 'Clean Code' retningslinjerne kap 1-3

- Spørgsmål til TA (M01TA):
  - Wiki på noticemedan er det ok?
  - Har du nogle gode anbefalinger/råd på hvad vi skal gøre her i starte af projektet?
  - Uoverkommeligt at kigge ind i noticemedan?

Møde (M01TA):
- Fastlagt hvordan man deler arbejde ud
- Man skal tænke en del mere på adskillelse. Meget mindre kobling og mere kohesion. Ting skal være et produkt i sig selv.
- Skrive navne i commit (e.g. Emil/Simon)
- TA har tid alle dage efter 12.
- Scrum: arbejde 1-2 uge og lave en release (fokuser på én feature af gangen 'fx korttegning') som KAN KØRES; er nogenlunde stabil.
- Lav releases hver anden uge.
- KD-trie: Inddelingen af data (lærer vi om senere)
- Mercator projection (mange bytter om fra long/lat).
- Parsing: Openstreetmap (wikipedia).