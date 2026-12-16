# Frontenddokumentasjon

Start alltid med [`current-work.md`](./current-work.md). Tabellen under ruter videre til dokumentene
som er relevante for oppgaven; hele dokumentsettet skal ikke leses som standard.

| Oppgave                                       | Les                                                                                                    |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Aktiv leveranse og neste steg                 | [`current-work.md`](./current-work.md)                                                                 |
| API-, query- eller dataeierskap               | [`architecture.md`](./architecture.md) og [`ADR-002`](./adr/002-state-data-and-api.md)                 |
| Lokal ytelsesmåling eller utsatte kandidater  | [`performance/README.md`](./performance/README.md)                                                     |
| Arkitektur, lagdeling eller dataeierskap      | [`architecture.md`](./architecture.md) og relevante [`ADR-er`](./adr/README.md)                        |
| Routes, roller eller produktadferd            | [`product-behavior.md`](./product-behavior.md)                                                         |
| UI, responsivitet eller visuell kontrakt      | [`product-design-rules.md`](./product-design-rules.md)                                                 |
| Lokal utvikling, kvalitetsporter eller build  | [`development-and-operations.md`](./development-and-operations.md)                                     |
| Avhengigheter og kompatibilitet               | [Installasjon](./development-and-operations.md#lokal-utvikling) og [låsfil](../package-lock.json)      |
| Playwright, testdata eller visuelle snapshots | [`e2e-harness.md`](./e2e-harness.md) og [`visual-regression-matrix.md`](./visual-regression-matrix.md) |

## Dokumentroller

Oppdater kilden som eier endringen samtidig med kode, tester eller arbeidsflyt. Lenk til den
fra andre dokumenter.

- Oppdater `current-work.md` når mål, omfang, fase, blokkering eller neste steg endres. Fjern
  fullførte steg og behold åpne spørsmål. Legg løpende oppsummeringer i chatten.
- Oppdater produktadferd og designregler ved endringer i brukerflyt eller UI. Ved endret
  arkitekturbeslutning, oppdater arkitekturen og skriv en ny [ADR](./adr/README.md) som viser
  hvilken beslutning den erstatter.
- Hold driftsinstruksen og testdokumentene i samsvar med [npm-skriptene](../package.json),
  [CI](../.github/workflows/ci.yml) og Playwright-konfigurasjonene når kommandoer eller krav endres.
- Bruk [arkivet](./archive/README.md) og Git-historikken ved konkrete uavklarte spørsmål eller
  sammenligninger. Sjekk eldre vurderinger mot senere beslutninger, kode og tester.

Maskinelle baselines og guardkontrakter eies av `scripts/`; de er ikke dokumentkontekst.
