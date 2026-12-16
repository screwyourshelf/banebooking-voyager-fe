# Banebooking frontend

Svelte 5/SvelteKit-klient for Banebooking. Backend ligger i det separate
[backend-repoet](https://github.com/screwyourshelf/banebooking-voyager-be).

## Start lokalt

Bruk Node 24 LTS (`fnm use`) og prosjektets npm 10.9.9 til installasjonen. Bootstrapen endrer
ikke global npm:

```bash
npm exec --yes --package=npm@10.9.9 -- npm ci
npm run dev
```

Frontend bruker `/api` via Vites proxy til `http://localhost:5015`. Start backend og lokal
PostgreSQL fra backend-repoet. Se [utviklings- og driftsinstruksen](./docs/development-and-operations.md)
for konfigurasjon, testing via lokal IP og produksjonsbuild.

## Dokumentasjon og verifikasjon

Start med [prosjektinstruksen](AGENTS.md) og [aktiv status](docs/current-work.md).
[Dokumentoversikten](docs/README.md) viser hvor arkitektur, produktadferd og testkrav vedlikeholdes.

Kjør `npm test` og `npm run check` for rask lokal kontroll. `npm run verify:frontend` kjører hele
frontendporten i CI uten backend. Se [kvalitetsportene](docs/development-and-operations.md#kvalitetsporter)
for nettleserkrav, reell API-kontrakt og kontroller før publisering.
