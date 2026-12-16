# Banebooking frontend

Les [aktivt arbeid](docs/current-work.md) og sjekk `git branch --show-current`, `git status --short`,
`git diff` og `git diff --cached` før endringer. Bevar eksisterende arbeid. Ved `/start` eller
`fortsett`, ta bare det dokumenterte neste steget. Meld fra hvis ingen oppgave er aktiv.

Velg relevante kontrakter i [dokumentoversikten](docs/README.md). Ved avvik beskriver kode,
tester og kjørbare porter dagens adferd. Avklar eventuelle konflikter med godkjente krav.

## Kodegrenser

- Følg [arkitekturen](docs/architecture.md). Routes bruker bare offentlige feature-API-er
  (`index.ts`). Features importerer ikke hverandre. Bruk presise navn, typer og smale API-er
  fremfor generelle `helpers`, `common`, `misc` og brede `utils`.
- Bruk Svelte 5-runes, snippets og typet context. Ny kode skal ikke bruke legacy-syntaks.
  Hold `load` fri for sideeffekter. Ingen muterbar modulglobal state for bruker, sesjon og tenant.
- HTTP, auth, nettleserlagring og eksterne tjenester går gjennom `src/lib/platform`. Bare dette
  laget importerer Supabase og Sentry. Komponenter gjør ingen HTTP-kall direkte. Backend avgjør tilgang.
- Følg [designreglene](docs/product-design-rules.md). Bare `src/lib/ui/primitives` importerer
  Bits UI. Routes og features bruker offentlig UI, som eier produktstyling. Ingen lokale
  varianter eller overstyringer via `class`, `style` eller interne selektorer. Forbedre delt UI
  ved behov.
- Eneste stylingunntak er datadrevet visualiseringsgeometri og den maskinlåste oppstartsflaten
  i `src/app.html`. Før appstart tillates også én privat nøkkel i `sessionStorage` for å hindre
  gjentatte omlastinger. Se [ADR-005 til ADR-007](docs/adr/README.md).

## Endring og kontroll

Kartlegg adferd, dataflyt og tester før du endrer kode. Spor regelen fra eier til berørte
konsumenter. Avgrens én endring og gjenbruk eksisterende domene-, plattform- og UI-kontrakter.
Legg tester ved koden. Dekk endret og bevart adferd, feil og nytt forsøk der det er relevant. Følg
[vedlikeholdsreglene](docs/README.md#dokumentroller) i samme endring.

Tilpass kontrollene til risikoen. Lokalt brukes `npm test` og `npm run check`. CI kjører hele
frontendporten med `npm run verify:frontend`.
Se [driftsinstruksen](docs/development-and-operations.md#kvalitetsporter) for forutsetninger,
API-tester og publiseringskrav. Gjennomgå diffen og kjør `git diff --check`. Rett relevante funn.
Kjør berørte kontroller på nytt og rapporter endringer, verifikasjon, eventuelle commits og restarbeid.

Backendendringer krever eksplisitt fullstackomfang. Hold commits separate og verifiser kontrakten
samlet. Push, PR, merge og deploy krever eksplisitt godkjenning for den aktuelle leveransen.
