# Utviklings- og driftsinstruks

Dette er den aktive kjøre- og byggkontrakten for SvelteKit-frontenden. Den beskriver lokale
forutsetninger og statiske produksjonsartefakter, men utfører eller autoriserer ikke ekstern deploy.

## Lokal utvikling

Bruk Node 24 LTS (`fnm use` leser `.nvmrc`). Installer den låste pakkegrafen og start Vite fra frontend-repoet:

```bash
npm exec --yes --package=npm@10.9.9 -- npm ci
npm run dev
```

`packageManager` og `engines.npm` låser installasjonsverktøyet til npm 10.9.9. Bruk samme
bootstrap ved endringer i pakkegrafen, for eksempel
`npm exec --yes --package=npm@10.9.9 -- npm install`. CI velger samme versjon på den midlertidige
runneren før `npm ci`; lokale kommandoer endrer ikke brukerens globale npm. Bakgrunn for valget
og verifisert peer-graf finnes i [leveransenotatet](./archive/avhengighetsoppgradering-2026-10.md).
Ved oppgradering av Hugeicons, sjekk ikonene mot de visuelle referansene før versjonslåsen
endres. Ved bruk av Kit-spesifikke funksjoner fra `runed`, vurder de tidligere auditfunnene
for valgfrie avhengigheter på nytt mot dagens pakkegraf.

SvelteKit 3-konfigurasjonen eies av `sveltekit(...)` i `vite.config.ts`. Bibliotekimporter bruker
Node-subpaths fra `package.json` (`#lib/*`) med eksplisitte kildefilendelser. `src/params.ts`
er frameworkinngang for tenant-matcheren. Typekontrollens omfang viderefører kildefiler og
Vite-konfigurasjon; Knip registrerer den nye params-inngangen eksplisitt.

Dev- og previewserveren videresender `/api` til `http://localhost:5015`.
Den interne miljøvariabelen `BANEBOOKING_API_PROXY_TARGET` kan velge en isolert lokal backend;
den bygges ikke inn som offentlig runtimekonfigurasjon. Start backenden fra det
separate `backend/`-repoet når en arbeidsflate trenger reelle API-svar. Utviklingsauth er bare
tilgjengelig i Vites development-modus og er aldri del av produksjonsbuilden.

Offentlig runtimekonfigurasjon kan legges i en lokal `.env`-fil. Verdiene bygges inn i klienten og
må derfor aldri være hemmeligheter.

| Variabel                        | Betydning                                                              |
| ------------------------------- | ---------------------------------------------------------------------- |
| `VITE_API_BASE_URL`             | Valgfri absolutt API-base; tom verdi bruker samme origin og `/api`     |
| `VITE_DEFAULT_SLUG`             | Fallback-tenant for lokal utvikling, standard `aas-tennisklubb`        |
| `VITE_TENANT_SLUG`              | Autoritativ tenant i en dedikert klubbbuild; utelates for multi-tenant |
| `VITE_ENABLE_IDRETTENS_ID`      | Aktiverer Idrettens ID bare når verdien er eksakt `true`               |
| `VITE_SUPABASE_URL`             | Offentlig Supabase-prosjekt-URL for produksjonsauth                    |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Offentlig publishable key; aldri service-role key                      |
| `VITE_SENTRY_DSN`               | Valgfri browser-DSN; adapteren er bare aktiv i produksjonsmodus        |
| `VITE_BASE_PATH`                | Tom for root-hosting, ellers normalisert understi som `/banebooking`   |
| `VITE_STATIC_HOST`              | `cloudflare-pages` eller `github-pages`; velger statisk fallback       |
| `BANEBOOKING_STATIC_OUTPUT_DIR` | Valgfri relativ artefaktmappe; standard er `dist`                      |

### Testing fra en annen enhet på lokalnettet

Start backend og PostgreSQL som beskrevet i backend-repoets README. Start deretter frontend:

```bash
VITE_API_BASE_URL= VITE_BASE_PATH= npm run dev -- --host 0.0.0.0 --port 5173 --strictPort
```

Åpne `http://<maskinens-lokale-IP>:5173/aas-tennisklubb` fra samme nettverk.
Browseren bruker samme origin for `/api`; Vite videresender til backend på localhost:5015.
Det er ikke nødvendig å eksponere database eller backendport på lokalnettet.
De lokale utviklingsprofilene finnes under **Testinnlogging** på innloggingssiden.

## Kvalitetsporter

Kjør fra frontendroten. [Skriptene i package.json](../package.json) definerer innholdet i portene.
Installer Chromium med `npx playwright install chromium` før første nettlesertest.

| Formål                                                  | Kommando                      | Forutsetninger og dekning                                                                  |
| ------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------ |
| Rask lokal kontroll                                     | `npm test` og `npm run check` | Vitest og statiske kontroller uten backend                                                 |
| Hele [frontendporten i CI](../.github/workflows/ci.yml) | `npm run verify:frontend`     | Rask kontroll, visuelle tester og produksjonstester uten backend. Krever Chromium og macOS |
| Visuelle referanser alene                               | `npm run test:e2e:visual`     | Chromium og macOS. Testene leverer egne API-svar                                           |
| Begge produksjonsbygg                                   | `npm run test:e2e:production` | Chromium, artefaktkontroll og routetester uten backend                                     |
| Reelle API-flyter og visuelle tester                    | `npm run test:e2e`            | [Lokal backend og PostgreSQL](./e2e-harness.md), Chromium og macOS for referansene         |

Kjør `git diff --check` separat, også med `--cached` for endringer i indeksen.
`npm run check` kontrollerer formatering. `npm run format` og `npm run lint:fix` skriver til filer.
Oppdater bare visuelle referanser ved en godkjent [visuell kontraktendring](./visual-regression-matrix.md).
Se også [kravene før publisering](#før-publisering).

### Statiske kontroller

`check` kjører Svelte-typekontroll, arkitektur-, legacy-, statisk analyse- og designsystemgrenser,
de håndhevende theme-, cascade-, fixture-, produksjonstre- og stylingbaselineportene, lint og
formatkontroll. Stylingløftet har null legacydiagnostics. Designsystemgrensen validerer aktiv
Svelte-anatomi, CSS-klasser, `data-ui`, primitives, slots, utilities og tokens toveis, mens den
separate permanente visualiseringskontrakten bare tillater registrert datadrevet geometri.
Produksjonstreet inkluderer også `src/app.html` og håndhever ADR-007-flatens eksakte inline-CSS,
eneste styleattributt og synkronisering mot de elleve `--app-startup-*`-rollene.
De bindende stylingkravene ligger i ADR-006, ADR-007 og de kjørbare kontrollene.

### Reproduserbar statisk analyse

Kjør den repoeide død-kode-, eksport-, import- og direkte avhengighetskontrollen med:

```bash
npm run static-analysis:check
```

Knip 6.43.0 er eksakt pinnet i `devDependencies`. [`knip.json`](../knip.json) registrerer isolerte
stylingfixtures og det dynamiske produksjonstretestscriptet som eksplisitte innganger. Den navngitte
kontrollen avviser alle døde runtimefiler, typer og verdi-exports samt pakke-, binary-, ulistet- og
uoppløst-importfunn; det finnes ingen allowlist.

Håndskrevne filer i `src/lib/contracts` beskriver bare transportflaten som frontenden faktisk
konsumerer. DTO-deler som bare inngår i en eksportert respons er private typer i samme modul. Nye
endpointkontrakter legges til når en frontendkonsument implementeres, eller genereres samlet fra en
autoritativ API-spesifikasjon; en manuell, ubrukt kopi av hele backendgrafen skal ikke vedlikeholdes.

## Produksjonsbuild og hosting

Bruk den eksplisitte hostkommandoen; begge skriver som standard til `dist/`:

```bash
npm run build:cloudflare-pages
npm run build:github-pages
```

- Cloudflare Pages-artefaktet bruker `index.html` som SPA-fallback og inkluderer `_redirects`.
- GitHub Pages-artefaktet bygges med `/banebooking` som base path, bruker `404.html` som fallback og
  inkluderer `.nojekyll`.
- `auth/callback` prerendres; tenant-rutene håndteres av hostfallbacken og klientrouteren.

Cloudflare Pages bruker Node-versjonen fra `.nvmrc`. I både production- og previewmiljøet settes
`SKIP_DEPENDENCY_INSTALL=1`, slik at Pages ikke installerer med sin egen npm-versjon. Byggkommandoen
installerer og kontrollerer den låste grafen med prosjektets npm før det statiske artefaktet bygges:

```bash
npm exec --yes --package=npm@10.9.9 -- npm ci && npm exec --yes --package=npm@10.9.9 -- npm ls && npm run build:cloudflare-pages
```

`packageManager` alene velger ikke installasjonsversjonen i Pages. Kontroller faktisk npm-versjon,
gyldig pakkegraf og deployresultat i byggloggen når hostingoppsettet endres.

### Før publisering

Før et artefakt publiseres, kjør minst `npm test`, `npm run check`, `npm run test:e2e` og
`npm run test:e2e:production`, og kontroller `npm audit`. `npm run check` inkluderer den statiske
analysen over. Selve opplastingen til Cloudflare Pages eller GitHub Pages er en ekstern endring og
skal bare gjøres etter eksplisitt godkjenning.

Detaljer om testdata og prosesseierskap finnes i [`e2e-harness.md`](./e2e-harness.md), og den aktive
snapshotdekningen beskrives i [`visual-regression-matrix.md`](./visual-regression-matrix.md).
Stylingguardene og deres maskinelle baseline eies av `scripts/styling-guards/`; gjeldende route-,
fallback- og bundlekrav håndheves av produksjons-E2E og `scripts/verify-production-builds.mjs`.

## Publisering fra hovedbranch

[`Frontend quality gates`](../.github/workflows/ci.yml) kjører på pull requests mot `main` og
push til `main`, og kan startes manuelt. Jobben installerer den låste pakkegrafen og Chromium.
Bruk denne kommandoen for å kjøre samme [frontendport](#kvalitetsporter) lokalt med npm 10.9.9.

```bash
npm exec --yes --package=npm@10.9.9 -- npm run verify:frontend
```

CI bruker Node.js 24 og macOS 15 og endrer ikke snapshots eller baselines. Ingen hemmeligheter eller
backendtilgang er nødvendig, heller ikke for pull requests fra forks.

Backendens CI tester API-kontrakten mot PostgreSQL og en fast frontendcommit. Frontendpush
starter ikke denne jobben. Se [CI-fordelingen](./e2e-harness.md#ci-fordeling-mellom-repoene)
for valg av `frontend_ref` ved manuell kjøring og oppdatering av den låste referansen.

Workflowen publiserer ikke nettstedet. Eventuell automatisk hosting ved push styres utenfor
repoet. Kontroller hostingtjenestens byggestatus etter publisering. For å blokkere merge
ved feil må `Frontend quality gates` settes som påkrevd statuskontroll i GitHub-regelsettet;
workflowfilen endrer ikke repoets regelsett.
