# hygraph spec

Den tekniske udgave af kravspec 4. `*` = påkrævet.

## Enums

- `DayOfWeek`: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday
- `SessionType`: Personal, ArcaWod, ArcaEndurance, ArcaStrength, ArcaMobility, Swimming, Running
- `RmType`: OneRepMax, FiveRepMax

## Models

### StrengthExercise

| Felt        | Type                          |
| ----------- | ----------------------------- |
| name\*      | Single line text, unik, title |
| equipment   | Single line text              |
| description | Multi line text               |
| oneRepMax   | Float, kg                     |
| fiveRepMax  | Float, kg                     |

### WarmupExercise og MobilityExercise

To modeller med samme felter.

| Felt        | Type                          |
| ----------- | ----------------------------- |
| name\*      | Single line text, unik, title |
| equipment   | Single line text              |
| description | Multi line text               |
| maxWeight   | Float, kg                     |
| duration    | Float, minutter               |

### TrainingSession

| Felt          | Type                           | Vises ved         |
| ------------- | ------------------------------ | ----------------- |
| dayOfWeek\*   | DayOfWeek                      | Alle              |
| sessionType\* | SessionType                    | Alle              |
| name\*        | Single line text, title        | Alle              |
| warmup        | WarmupSessionExercise, flere   | Personal          |
| strength      | StrengthSessionExercise, flere | Personal          |
| mobility      | MobilitySessionExercise, flere | Personal          |
| duration      | Float, minutter                | Alle              |
| distance      | Float, km                      | Running           |

`duration` er den forventede tid, fx 30, og udfyldes ved Swimming og Running.

### WeeklyTrainingPlan

Der findes kun én entry.

| Felt             | Type                                 |
| ---------------- | ------------------------------------ |
| name\*           | Single line text, title              |
| trainingSessions | Reference til TrainingSession, flere |

Listens rækkefølge bestemmer rækkefølgen af pas på samme dag.

## Components

Session Exercise (kravspec 4.4) er delt i tre, så hver kun refererer til sit eget bibliotek, og RM-felter kun findes på styrke.

### StrengthSessionExercise

| Felt         | Type                           |
| ------------ | ------------------------------ |
| exercise\*   | Reference til StrengthExercise |
| sets         | Int                            |
| reps         | Single line text               |
| weight       | Float, kg                      |
| rmPercentage | Float                          |
| rmType       | RmType                         |
| notes        | Multi line text                |

Udfyld enten `weight` eller `rmPercentage` og `rmType`.

### WarmupSessionExercise og MobilitySessionExercise

To components med samme felter.

| Felt       | Type                                                |
| ---------- | --------------------------------------------------- |
| exercise\* | Reference til WarmupExercise eller MobilityExercise |
| sets       | Int                                                 |
| reps       | Single line text                                    |
| weight     | Float, kg                                           |
| duration   | Float, minutter                                     |
| notes      | Multi line text                                     |

## Regler for websitet

- `name` vises kun for Personal. De øvrige typer får navn efter træningstypen.
- Hygraph returnerer kun 10 entries som standard, så `first` sættes på alle lister (højst 100).
- En RM-opdatering skal både gemmes og publiceres.
