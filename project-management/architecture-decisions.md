# architecture decisions

## modern nuxt folder structure

```
app/
  assets/scss/
  components/
  composables/
  pages/
    index.vue            forside
    session/[id].vue     træningspas
    score.vue            maxvægte
server/
  api/
  graphql/               .graphql-filer
  utils/hygraph.ts
shared/
  types/                 genererede typer
  utils/                 beregning af vægt og datoer
```

Mapper oprettes først, når der er en fil til dem.

## modern nuxt files structure

- Komponenter navngives i PascalCase.
- Composables starter med `use`.

## data fetching

- Browseren kalder kun egne Nitro-routes. Hygraph-kald sker på serveren.
- `server/utils/hygraph.ts` er det eneste sted, der kalder Hygraph. Den sender query og token og håndterer fejl.
- Queries og mutations ligger som `.graphql`-filer i `server/graphql/`. Codegen genererer typerne ud fra dem.
- Forsiden henter hele ugen med øvelser i ét kald, så et træningspas åbner uden et nyt.
- Læsning bruger Nitros cache med standardindstillinger. RM-opdateringer caches ikke.

## security

- Der er ingen login i MVP. Alle med URL'en kan se planen og ændre RM-værdier.
- Hygraph-token ligger i en miljøvariabel og læses kun på serveren via `runtimeConfig`.
- Serveren afviser RM-værdier, der ikke er tomme eller tal på mindst 0.

## dato og tid

- "I dag" og ugens datoer beregnes i `Europe/Copenhagen`, fordi Vercels servere kører i UTC.
