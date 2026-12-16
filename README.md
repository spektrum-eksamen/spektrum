# SPEKTRUM

Eksamensprojekt, 2. semester, Multimediedesign, Erhvervsakademi København, 2026.

## Om projektet

Vi har lavet en visuel identitet og en hjemmeside til smykkedesigneren Jonas Lykholt og hans brand SPEKTRUM.

Hjemmesiden er et digitalt arkiv. Alle smykkerne er solgt, så de vises som inspiration. Vil man have noget lignende, kan man skrive til Jonas.

På sitet kan man:

- se alle smykker i arkivet, sorteret efter år, og filtrere på type
- åbne en side for hvert smykke
- læse journalen, om Jonas og FAQ
- se, hvordan man bestiller (formularen på Sig hej er ikke koblet til endnu)

Fotoene er Jonas' egne. Han havde ikke nok, så nogle er lavet i Adobe Firefly ud fra hans smykker.

## Links

- Hjemmeside: https://spektrum-arkiv.netlify.app
- GitHub: https://github.com/spektrum-eksamen/spektrum
- Figma: https://www.figma.com/design/TSLH7XVcKmQPJm1VPQetZX/SPEKTRUM?node-id=490-123&t=x0JEW0CAYzkAiZsq-1

## Teknologier

- **Astro** til siderne, et fælles layout og komponenter
- **HTML og CSS**, mobil først
- **JavaScript** kun til filteret i Arkiv
- **Supabase** til smykkerne (tabellen `smykker`)
- **Netlify** til hosting
- **GitHub** til samarbejde

## Kom i gang

Du skal have Node.js installeret.

```bash
git clone https://github.com/spektrum-eksamen/spektrum.git
cd spektrum
npm install
npm run dev
```

Åbn http://localhost:4321 i browseren.

## Mapper

```
public/images/   fotos (arkiv og sider)
public/fonts/    DM Mono og Work Sans
src/layouts/     Layout.astro, som alle sider bruger
src/components/  Header, Footer, Kort, Knap, Link osv.
src/pages/       én fil pr. side
src/styles/      CSS delt i små filer
```

## Sider

| Side    | Fil                         | Data     |
| ------- | --------------------------- | -------- |
| Forside | `pages/index.astro`         | Supabase |
| Arkiv   | `pages/arkiv/index.astro`   | Supabase |
| Værk    | `pages/arkiv/[vaerk].astro` | Supabase |
| Journal | `pages/journal.astro`       | HTML     |
| Om      | `pages/om.astro`            | HTML     |
| FAQ     | `pages/faq.astro`           | HTML     |
| Sig hej | `pages/sig-hej.astro`       | HTML     |

Alle sider bruger `Layout.astro` med header og footer. Sidens indhold kommer ind i `<slot />`.

## Data fra Supabase

Vi henter smykkerne med `fetch`, når sitet bygges:

```astro
---
const url = "https://leaowdvwtgrlbkdnsgjj.supabase.co/rest/v1/smykker";
const key = "sb_publishable_…";

const smykker = await fetch(url, { headers: { apikey: key } }).then((res) => res.json());
---

{smykker.map((smykke) => <Kort smykke={smykke} />)}
```

Nøglen må gerne stå i koden, fordi den kun kan læse data.

Værksiderne laves med `getStaticPaths()` i `[vaerk].astro`. Den laver én side pr. smykke, så vi får 44 sider fra én fil.

## JavaScript

Det eneste script er filteret i Arkiv. Når man klikker på en type, får de andre kort `hidden`.

Resten virker uden JavaScript:

- årene i Arkiv bruger links og CSS `:target`
- mobilmenuen og FAQ bruger `<details>`

## CSS

Vi skriver CSS til mobil først og tilføjer desktop med `@media (min-width: 1024px)`. Farver, afstande og skrifter ligger som variabler i `1-tokens.css`.

Hover er hurtig (0,2–0,4 s), og kun lyset over fotoene er langsomt. Har man slået animationer fra, står alt stille.

## Tilgængelighed

- Links og knapper er mindst 44 px høje på mobil.
- Teksten har høj kontrast mod baggrunden.
- Alle fotos har alt-tekst.

## Git

Vi laver hver opgave på sin egen branch og merger den ind i `main` med en pull request.

## Deployment

Netlify bygger sitet, hver gang vi pusher til `main` (`npm run build`, mappen `dist`).

Sitet er skjult for søgemaskiner (`noindex`), fordi det er et eksamensprojekt.

## Lavet af

Daria, Mona og Sebastian
