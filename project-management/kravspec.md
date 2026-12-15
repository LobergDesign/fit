# Kravspecifikation – Personal Training

## 1. Formål

Et simpelt, personligt Nuxt-website, der fungerer som min digitale træningsplan med Hygraph som CMS.

Websitet skal give mig et hurtigt overblik over ugens træning, indholdet af individuelle træningspas og mine aktuelle maxvægte.

Websitet er en træningsviewer – ikke et værktøj til træningsplanlægning eller tracking.

### 1.1 Grundprincipper

- Al træningsplanlægning foregår i Hygraph.
- Den samme træningsuge gentages, indtil den ændres.
- Kun 1RM og 5RM for styrkeøvelser kan redigeres på websitet.
- Øvelser genanvendes fra centrale øvelsesbiblioteker.
- Træningspas kan være selvdefinerede eller prædefinerede.
- Information vises kun, når den er relevant.
- Websitet er til personlig brug.

## 2. Frontend

Websitet består af tre primære views.

### 2.1 Forside – Weekly Training

Forsiden består af to primære områder: en slider med træningspas og en samlet liste over ugens træning.

**Slider**

- Viser ét træningspas ad gangen.
- Viser som standard dagens eller næste kommende træningspas.
- Mulighed for at navigere mellem træningspas.
- Træningspas vises i kronologisk rækkefølge.
- Flere træningspas på samme dag understøttes.
- Selvdefinerede træningspas kan åbnes.
- Prædefinerede træningspas viser al relevant information direkte i slideren.

Slideren viser følgende information:

- Navn
- Ugedag
- Dato
- Træningstype
- Eventuel varighed
- Eventuel distance

**Ugens træningsplan**

Under slideren vises en kompakt liste over alle træningspas i indeværende uge.

Eksempel:

- Tirsdag – Upper Body
- Onsdag – ARCA WOD
- Torsdag – Lower Body
- Fredag – Mobility
- Fredag – Svømning
- Søndag – Løb

Listen skal:

- Vise ugedag og træningspassets navn.
- Vise alle ugens træningspas.
- Vise flere træningspas på samme dag som separate elementer.
- Være sorteret kronologisk.
- Give mulighed for at vælge det tilsvarende træningspas i slideren.
- Ikke vise øvelser eller øvrige træningsdetaljer.
- Ikke vise tomme dage eller hviledage.

### 2.2 Training Session

En detaljeside for selvdefinerede træningspas.

Træningspasset opdeles i tre sektioner:

1. Warm-up
2. Strength
3. Mobility

**Warm-up**

- Øvelsesnavn
- Sæt og gentagelser
- Vægt
- Varighed
- Eventuelle instruktioner

**Strength**

- Øvelsesnavn
- Sæt og gentagelser
- Planlagt træningsvægt i kg
- Procent af RM, hvis relevant
- Aktuel 1RM og 5RM
- Eventuelle instruktioner
- Mulighed for at opdatere 1RM og 5RM

**Mobility**

- Øvelsesnavn
- Sæt og gentagelser
- Vægt
- Varighed
- Eventuelle instruktioner

**Generelle krav**

- Øvelser vises i den rækkefølge, der er defineret i Hygraph.
- Tomme sektioner skjules.
- Felter uden indhold skjules, med undtagelse af redigerbare RM-felter.
- Beskrivelse og udstyr skal kunne tilgås ved behov.
- Ændringer af RM-værdier opdaterer relevante beregnede træningsvægte.
- Træningspassets øvrige indhold kan ikke redigeres.

### 2.3 Exercise Max Weights

En samlet oversigt over styrkeøvelser og deres aktuelle maxvægte.

- Vise alle styrkeøvelser fra øvelsesbiblioteket.
- Vise aktuel 1RM og 5RM.
- Mulighed for at tilføje eller opdatere 1RM og 5RM.
- Ændringer gemmes i Hygraph.
- Ændringer afspejles på tværs af alle træningspas.
- Kun de aktuelle RM-værdier vedligeholdes.
- Ingen historik eller statistik.

## 3. Træningstyper

### 3.1 Selvdefinerede træningspas

Træningspas, hvor navn, øvelser og instruktioner defineres i Hygraph.

Et selvdefineret træningspas kan bestå af én eller flere af følgende sektioner:

- Warm-up
- Strength
- Mobility

Eksempelvis Upper Body, Lower Body, Full Body eller Mobility.

### 3.2 Prædefinerede træningspas

Faste træningstyper, som kan tilføjes til træningsugen uden at sammensætte et individuelt træningspas.

| Type             | Input                           |
| ---------------- | ------------------------------- |
| ARCA – WOD       | Ingen                           |
| ARCA – Endurance | Ingen                           |
| ARCA – Strength  | Ingen                           |
| ARCA – Mobility  | Ingen                           |
| Svømning         | Tid i minutter                  |
| Løb              | Distance i km og tid i minutter |

Ugedag og rækkefølge defineres for alle træningspas.

Prædefinerede træningspas:

- Har et automatisk defineret navn baseret på træningstypen.
- Indeholder ikke individuelle øvelser.
- Har ingen detaljeside.
- Vises i både slideren og ugens træningsplan.
- Kan ikke redigeres fra websitet.

Varighed og distance er planlagte værdier, ikke registreringer af gennemført træning.

## 4. Hygraph – Content Models

Hygraph fungerer som den centrale kilde til øvelser, træningspas, træningsplan og maxvægte.

### 4.1 Strength Exercise

Bibliotek over genanvendelige styrkeøvelser.

| Felt         | Indhold       | Påkrævet |
| ------------ | ------------- | -------- |
| Name         | Øvelsens navn | Ja       |
| Equipment    | Udstyr        | Nej      |
| Description  | Beskrivelse   | Nej      |
| One Rep Max  | 1RM i kg      | Nej      |
| Five Rep Max | 5RM i kg      | Nej      |

Hver øvelse har ét centralt sæt RM-værdier, uanset hvor mange træningspas den indgår i.

### 4.2 Warm-up Exercise

Bibliotek over genanvendelige opvarmningsøvelser.

| Felt        | Indhold             | Påkrævet |
| ----------- | ------------------- | -------- |
| Name        | Øvelsens navn       | Ja       |
| Equipment   | Udstyr              | Nej      |
| Description | Beskrivelse         | Nej      |
| Max Weight  | Maxvægt i kg        | Nej      |
| Duration    | Varighed i minutter | Nej      |

Værdier vedligeholdes udelukkende i Hygraph.

### 4.3 Mobility Exercise

Bibliotek over genanvendelige mobility-øvelser.

| Felt        | Indhold             | Påkrævet |
| ----------- | ------------------- | -------- |
| Name        | Øvelsens navn       | Ja       |
| Equipment   | Udstyr              | Nej      |
| Description | Beskrivelse         | Nej      |
| Max Weight  | Maxvægt i kg        | Nej      |
| Duration    | Varighed i minutter | Nej      |

Værdier vedligeholdes udelukkende i Hygraph.

### 4.4 Session Exercise

Definerer, hvordan en øvelse skal udføres i et specifikt træningspas.

| Felt          | Indhold                  | Påkrævet         |
| ------------- | ------------------------ | ---------------- |
| Exercise      | Reference til øvelse     | Ja               |
| Sets          | Antal sæt                | Nej              |
| Reps          | Antal gentagelser        | Nej              |
| Weight        | Fast vægt i kg           | Nej              |
| RM Percentage | Procent af RM            | Nej              |
| RM Type       | 1RM eller 5RM            | Ved RM-beregning |
| Duration      | Varighed i minutter      | Nej              |
| Notes         | Specifikke instruktioner | Nej              |

Samme øvelse skal kunne anvendes i flere træningspas med forskellige sæt, gentagelser, vægte og instruktioner.

### 4.5 Training Session

Definerer et individuelt træningspas i den ugentlige træningsplan.

| Felt         | Indhold                           |
| ------------ | --------------------------------- |
| Name         | Navn, ved Personal                |
| Day of Week  | Mandag – søndag                   |
| Session Type | Træningstype                      |
| Warm-up      | Ordnet liste af Session Exercises |
| Strength     | Ordnet liste af Session Exercises |
| Mobility     | Ordnet liste af Session Exercises |
| Duration     | Varighed i minutter               |
| Distance     | Distance i km                     |
| Notes        | Eventuelle instruktioner          |

**Session Type**

- Personal
- ARCA WOD
- ARCA Endurance
- ARCA Strength
- ARCA Mobility
- Swimming
- Running

**Betingede felter**

De relevante felter afhænger af den valgte træningstype.

- Personal: Navn, Warm-up, Strength, Mobility og Notes.
- ARCA: Ingen yderligere træningsdata.
- Swimming: Duration.
- Running: Duration og Distance.

Alle træningstyper kræver en ugedag.

### 4.6 Weekly Training Plan

Den overordnede tilbagevendende træningsplan.

| Felt              | Indhold                     |
| ----------------- | --------------------------- |
| Name              | Træningsplanens navn        |
| Training Sessions | Ordnet liste af træningspas |

**Funktionelle krav**

- Der findes én central træningsplan.
- Træningsplanen gentages automatisk hver uge.
- Træningsplanen kan løbende ændres i Hygraph.
- Antallet af træningspas er fleksibelt.
- Flere træningspas kan placeres på samme ugedag.
- Træningspas kan tilføjes, fjernes og ændres.
- Selvdefinerede og prædefinerede træningspas kan kombineres.
- Antallet af træningspas bestemmes af antallet af tilknyttede pas.
- Rækkefølgen af træningspas på samme dag bestemmes i Hygraph.
- Der er ingen Active-status eller håndtering af flere træningsprogrammer.

## 5. Forretningslogik

### 5.1 Uge og dato

- En træningsuge starter mandag og slutter søndag.
- Træningspas er knyttet til en ugedag, ikke en fast dato.
- Den aktuelle dato bestemmes ud fra kalenderugen.
- Træningsplanen gentages automatisk hver uge.
- Ændringer i Hygraph afspejles på websitet.

### 5.2 Valg af aktuelt træningspas

Slideren vælger automatisk et træningspas efter følgende prioritering:

1. Dagens første træningspas.
2. Næste kommende træningspas i indeværende uge.
3. Første træningspas i næste uge.

Alle træningstyper indgår i prioriteringen.

Hvis slideren viser et kommende træningspas fra næste uge, skal datoen gøre dette tydeligt. Listen under slideren viser fortsat indeværende uge.

Der registreres ikke, om et træningspas er gennemført.

### 5.3 Flere træningspas på samme dag

- Et ubegrænset antal træningspas kan tilknyttes samme ugedag.
- Træningspas behandles som selvstændige elementer.
- Rækkefølgen defineres i Hygraph.
- Slideren navigerer mellem individuelle træningspas, ikke ugedage.
- Der er ikke behov for at angive et specifikt klokkeslæt.

### 5.4 Beregning af træningsvægt

En styrkeøvelse kan have en fast træningsvægt eller en vægt baseret på en procentdel af 1RM eller 5RM.

Træningsvægt = RM × (procent / 100)

Eksempel:

- Back Squat 1RM: 120 kg
- Træningsinstruktion: 5 × 5 ved 75 % af 1RM
- Beregnet træningsvægt: 90 kg

**Regler**

- Beregnet træningsvægt vises i kg.
- Faste træningsvægte påvirkes ikke af RM-opdateringer.
- RM-baserede vægte anvender altid den aktuelle RM-værdi.
- Fast vægt og procentbaseret vægt må ikke defineres samtidigt for samme træningsinstruktion.
- Manglende RM-værdier skal fremgå tydeligt.
- Manglende RM-værdier må ikke resultere i en beregnet vægt på 0 kg.
- RM-beregninger anvendes kun til styrkeøvelser.
- Ingen automatisk estimering af RM.
- Ingen automatisk afrunding til tilgængelige vægtskiver.

### 5.5 Opdatering af maxvægte

- 1RM og 5RM kan opdateres uafhængigt.
- Decimaltal understøttes.
- Negative værdier accepteres ikke.
- Manglende værdier repræsenteres som tomme værdier.
- En opdatering erstatter den tidligere værdi.
- Ingen historik gemmes.
- Opdatering kan foretages fra både maxvægtssiden og det enkelte træningspas.
- Ændringer gælder globalt for den pågældende øvelse.
- Brugeren får feedback på, om ændringen er gemt.

### 5.6 Prioritering af øvelsesdata

Øvelsesbiblioteket indeholder generelle oplysninger og referenceværdier.

Session Exercise indeholder den specifikke træningsinstruktion.

En specifik varighed angivet i træningspasset har forrang over standardvarigheden fra øvelsesbiblioteket.

En maxvægt fra øvelsesbiblioteket skal ikke automatisk betragtes som den planlagte træningsvægt.

## 6. Generelle krav

- Websitet skal kunne tilgås via en fast URL.
- Almindeligt Nuxt-website, ikke en native app eller PWA.
- Primært fokus på mobil brug under træning.
- Desktop understøttes.
- Websitet skal ikke indekseres.
- Kun autoriseret adgang må kunne ændre data.
- Navigationen skal være simpel og forudsigelig.
- Træningsinformation skal være hurtigt tilgængelig.
- Manglende data og fejl håndteres uden at ødelægge overblikket.
- UI/UX og tekniske implementeringsvalg defineres separat.

## 7. Out of Scope

- Træningsplanlægning fra websitet.
- Oprettelse eller sletning af øvelser fra websitet.
- Redigering af træningspas fra websitet.
- Flytning eller ændring af træningsdage fra websitet.
- Håndtering af flere træningsprogrammer.
- Alternative øvelser.
- Automatisk generering af træningsprogrammer.
- Automatisk progression.
- Træningsanbefalinger.
- Registrering af gennemført træning.
- Registrering af faktisk løftet vægt.
- Registrering af faktisk løbedistance eller svømmetid.
- Registrering af individuelle sæt og gentagelser.
- Træningshistorik og RM-historik.
- Statistik og grafer.
- Timere og stopure.
- Notifikationer.
- Gamification.
- Eksterne træningsintegrationer.
- Flere brugere.
- Native app eller PWA.

## 8. Acceptkriterier for MVP

### Hygraph

- [ ] Jeg kan oprette styrkeøvelser.
- [ ] Jeg kan oprette opvarmningsøvelser.
- [ ] Jeg kan oprette mobility-øvelser.
- [ ] Jeg kan sammensætte min træningsuge.
- [ ] Jeg kan tilføje selvdefinerede træningspas.
- [ ] Jeg kan tilføje prædefinerede ARCA-pas.
- [ ] Jeg kan tilføje svømning med varighed.
- [ ] Jeg kan tilføje løb med distance og varighed.
- [ ] Jeg kan tilføje flere træningspas på samme dag.
- [ ] Jeg kan definere rækkefølgen af dagens træningspas.

### Frontend

- [ ] Jeg kan tilgå websitet via en fast URL.
- [ ] Slideren viser dagens eller næste kommende træningspas.
- [ ] Jeg kan navigere mellem individuelle træningspas.
- [ ] Jeg kan se hele ugens plan under slideren.
- [ ] Jeg kan vælge et træningspas fra ugeoversigten.
- [ ] Jeg kan se flere træningspas på samme dag.
- [ ] Jeg kan åbne selvdefinerede træningspas.
- [ ] ARCA-pas vises uden detaljeside.
- [ ] Svømning viser planlagt varighed.
- [ ] Løb viser planlagt distance og varighed.
- [ ] Selvdefinerede træningspas opdeles i Warm-up, Strength og Mobility.
- [ ] Beregnede træningsvægte vises korrekt.
- [ ] Jeg kan se en samlet oversigt over RM-værdier.
- [ ] Jeg kan opdatere 1RM og 5RM fra maxvægtssiden.
- [ ] Jeg kan opdatere 1RM og 5RM direkte fra et træningspas.
- [ ] RM-opdateringer afspejles i alle relevante træningspas.
- [ ] Træningsugen gentages automatisk.

## 9. Succeskriterium

Jeg skal kunne åbne websitet, straks se hvad jeg skal træne, gennemføre min træning og lukke websitet igen.

Ingen administration under træning, med undtagelse af eventuel opdatering af mine maxvægte.
