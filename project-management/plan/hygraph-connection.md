# hygraph connection

Mål: Serveren kan kalde Hygraph med genererede typer.
Afhænger af: init-setup, hygraph-models

- [ ] Opret et Hygraph-token, der kan læse alt og opdatere og publicere StrengthExercise
- [ ] Læs endpoint og token fra miljøvariabler via `runtimeConfig`, lokalt og på Vercel
- [ ] Lav `server/utils/hygraph.ts` med fejlhåndtering
- [ ] Sæt codegen op, så `.graphql`-filer giver typer i `shared/types/`
