# SPEKTRUM

2. semester – Eksamensprojekt  
   Multimediedesigner | Erhvervsakademi København | 2026

## Om projektet

SPEKTRUM er et eksamensprojekt, hvor vi har udviklet visuel identitet og hjemmeside for smykkedesigneren Jonas Lykholt.

Hjemmesiden er et digitalt arkiv over Jonas' smykker. Alle smykker er solgt og står som inspiration. Sitet er bygget med Astro, mobil først, og smykkerne hentes fra Supabase.

Brugeren kan:

- se arkivet med alle smykker, sorteret efter år, og filtrere på type
- åbne en side for hvert smykke
- læse journalen (noter fra værkstedet)
- læse om Jonas, processen og ofte stillede spørgsmål
- skrive til Jonas i en formular

## Links

- Hjemmeside: https://spektrum-arkiv.netlify.app
- GitHub: https://github.com/spektrum-eksamen/spektrum
- Figma: https://www.figma.com/design/TSLH7XVcKmQPJm1VPQetZX/SPEKTRUM?node-id=490-123&t=x0JEW0CAYzkAiZsq-1

## Teknologier

| Teknologi     | Bruges til                                                        |
| ------------- | ----------------------------------------------------------------- |
| Astro         | Statisk site med sider, et fælles layout og komponenter med props |
| HTML og CSS   | Semantisk struktur, mobil først, CSS delt i filer efter emne      |
| JavaScript    | Kun typefilteret i Arkiv                                          |
| Supabase      | Database med smykkerne (tabellen `smykker`), hentet med `fetch`   |
| Netlify       | Hosting, formular (Netlify Forms) og automatisk deploy fra GitHub |
| Git og GitHub | Versionsstyring og samarbejde med branches og pull requests       |

## Kom i gang

Projektet kræver Node.js og npm.

```bash
git clone https://github.com/spektrum-eksamen/spektrum.git
cd spektrum
npm install
npm run dev
```

Hjemmesiden kan derefter ses på http://localhost:4321.

| Kommando          | Funktion                             |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Starter udviklingsserveren           |
| `npm run build`   | Bygger hjemmesiden til mappen `dist` |
| `npm run preview` | Viser det færdige build lokalt       |

## Projektstruktur

```
spektrum/
├── public/                     # filer, der kopieres direkte til sitet
│   ├── fonts/                  # DM Mono og Work Sans (woff2)
│   └── images/
│       ├── arkiv/2023–2026/    # 4 fotos pr. smykke, fx spktrm-2026-01-1.webp
│       └── site/               # sidefotos (Om, Journal, menu)
├── src/
│   ├── components/             # genbrugelige dele (Header, Kort, Knap …)
│   ├── layouts/
│   │   └── Layout.astro        # grundskabelonen for alle sider
│   ├── pages/                  # hver fil bliver en side
│   │   ├── index.astro
│   │   ├── arkiv/
│   │   │   ├── index.astro
│   │   │   └── [vaerk].astro
│   │   ├── journal.astro
│   │   ├── om.astro
│   │   ├── faq.astro
│   │   └── sig-hej.astro
│   └── styles/                 # CSS delt i filer efter emne
├── astro.config.mjs            # Astros indstillinger (standardfilen)
├── netlify.toml                # build-kommando til Netlify
└── package.json
```

## Sådan er Astro sat op

### En .astro-fil

En `.astro`-fil har to dele. Mellem de to `---` står JavaScript, der kører, når sitet bygges. Under står HTML'en.

```astro
---
import Layout from '../layouts/Layout.astro';
const titel = "Arkiv";
---

<Layout titel={titel}>
  <h1>{titel}</h1>
</Layout>
```

En `<style>` i filen gælder kun for den fil. Astro sørger selv for det.

### Layout og slot

Alle sider bruger `Layout.astro`. Det indeholder `<head>`, header, `<main>` og footer. Sidens eget indhold bliver sat ind, hvor der står `<slot />`.

| Prop          | Bruges til                                   | Standard                                          |
| ------------- | -------------------------------------------- | ------------------------------------------------- |
| `titel`       | Teksten i browserfanen: "Arkiv \| SPEKTRUM"  | "SPEKTRUM \| Håndlavede smykker af Jonas Lykholt" |
| `beskrivelse` | `<meta name="description">` til søgemaskiner | En fælles tekst om Spektrum                       |
| `aktiv`       | Hvilket menupunkt der får linjen over ordet  | ingen                                             |

### Props

Data sendes ind i en komponent som props, ligesom attributter i HTML. Komponenten læser dem med `Astro.props`:

```astro
<Knap href="/sig-hej/" type="udfyldt">Sig hej</Knap>
```

```astro
---
const { href, type = "omrids" } = Astro.props;
---
<a class={`knap knap--${type}`} href={href}><slot /></a>
```

### Routing

Astro laver en side for hver fil i `src/pages`. Filens sti bliver adressen:

| Fil                         | Adresse                                       |
| --------------------------- | --------------------------------------------- |
| `pages/index.astro`         | `/`                                           |
| `pages/arkiv/index.astro`   | `/arkiv/`                                     |
| `pages/arkiv/[vaerk].astro` | `/arkiv/spktrm-2026-01/` (én side pr. smykke) |
| `pages/journal.astro`       | `/journal/`                                   |
| `pages/om.astro`            | `/om/`                                        |
| `pages/faq.astro`           | `/faq/`                                       |
| `pages/sig-hej.astro`       | `/sig-hej/`                                   |

`index.astro` er mappens forside. Kantede parenteser i et filnavn betyder, at adressen varierer (se "Én side pr. smykke").

### Statisk build

Når Netlify kører `npm run build`, henter Astro data og laver almindelige HTML-sider i `dist`. Browseren får færdig HTML og skal ikke vente på data.

## Sider

| Side     | Indhold                                               | Data                                 |
| -------- | ----------------------------------------------------- | ------------------------------------ |
| Forside  | Hero, seneste smykker, citat, journal, invitation     | Supabase: smykker med `paa_forsiden` |
| Arkiv    | Alle smykker efter år, filter på type og år           | Supabase: alle smykker               |
| Værk     | Fotos, fakta, "Sådan foregår det", flere fra samme år | Supabase via `getStaticPaths`        |
| Journal  | Seneste indlæg og flere indlæg                        | HTML                                 |
| Om Jonas | Portræt, processen i fire trin, i dialog              | HTML                                 |
| FAQ      | Spørgsmål og svar i fem grupper                       | HTML                                 |
| Sig hej  | Formular og "Sådan foregår det"                       | Netlify Forms                        |

## Komponenter

| Komponent       | Props                                             | Bruges på                                                                     |
| --------------- | ------------------------------------------------- | ----------------------------------------------------------------------------- |
| `Header`        | `aktiv`                                           | Alle sider (via Layout). Menu på desktop, `<details>`-menu med fotos på mobil |
| `Footer`        | –                                                 | Alle sider (via Layout). Fire kolonner med links, logo og "Til toppen"        |
| `Logo`          | `class`                                           | Header og footer. SVG, farven følger teksten (`currentColor`)                 |
| `Pil`           | `retning` (`hoejre` eller `op`)                   | Knapper, links og NÆSTE. SVG, så pilen ser ens ud overalt                     |
| `Knap`          | `href`, `type` (`udfyldt` eller `omrids`), `knap` | SIG HEJ, SEND, SE ARKIVET. `knap={true}` giver en `<button>`                  |
| `Link`          | `href`, `pil`                                     | Understregede links og brødkrummer. `pil={false}` fjerner pilen               |
| `Kort`          | `smykke`, `lazy`                                  | Forside, Arkiv og Værk. Foto, nummer og type                                  |
| `Sektionslabel` | – (tekst i `<slot />`)                            | Linje og label over en sektion, fx "fra arkivet"                              |
| `Naeste`        | `href`, `ord`, `tekst`                            | Nederst på siderne. Fører videre til næste side                               |
| `Trin`          | –                                                 | Værk og Sig hej. De tre trin fra idé til smykke                               |
| `Henvisning`    | `tekst`                                           | Værk og Sig hej. "Spørgsmål? FAQ →"                                           |

## Data fra Supabase

Smykkerne ligger i tabellen `smykker` i Supabase. Sitet bruger kolonnerne `nummer`, `aar`, `type`, `metal` og `paa_forsiden`. En RLS-policy giver kun læseadgang, så den publishable nøgle må gerne stå i koden.

Hver side henter selv sine data i frontmatter:

```astro
---
const url = "https://leaowdvwtgrlbkdnsgjj.supabase.co/rest/v1/smykker?paa_forsiden=eq.true&order=nummer.asc";
const key = "sb_publishable_…";

const options = {
  headers: {
    apikey: key,
  },
};

const smykker = await fetch(url, options).then((res) => res.json());
---

{smykker.map((smykke) => <Kort smykke={smykke} />)}
```

- `?paa_forsiden=eq.true` henter kun de smykker, der er sat til forsiden.
- `&order=nummer.asc` sorterer dem.
- `.then((res) => res.json())` laver svaret om til et array af objekter.
- `.map()` laver ét `<Kort>` pr. smykke.

### Én side pr. smykke (`arkiv/[vaerk].astro`)

`getStaticPaths()` henter alle smykker og returnerer én adresse pr. smykke. Astro bygger så 44 sider fra én fil:

```js
export async function getStaticPaths() {
  // url, key og options som ovenfor
  const smykker = await fetch(url, options).then((res) => res.json());

  return smykker.map((smykke, i) => ({
    params: { vaerk: `spktrm-${smykke.nummer}` },
    props: {
      smykke: smykke,
      naeste: smykker[i + 1] || smykker[0],
      flere: smykker.filter((s) => s.aar === smykke.aar && s.nummer !== smykke.nummer).slice(0, 4),
    },
  }));
}
```

Navnet i `params` (`vaerk`) skal være det samme som i filnavnet (`[vaerk].astro`). `naeste` er smykket til NÆSTE nederst, og `flere` er op til fire andre fra samme år.

Ændres data i Supabase, skal sitet bygges igen, før det kan ses.

## JavaScript

Sitet har ét script: typefilteret i Arkiv.

```js
const knapper = document.querySelectorAll("#filtre button");
const alleKort = document.querySelectorAll(".kort");

knapper.forEach((knap) => knap.addEventListener("click", filtrer));

function filtrer(e) {
  const valgt = e.target.textContent; // fx "Ring"

  alleKort.forEach((kort) => {
    if (valgt == "Alle") {
      kort.hidden = false;
    } else {
      kort.hidden = kort.dataset.type != valgt;
    }
  });

  knapper.forEach((knap) => knap.setAttribute("aria-pressed", knap == e.target));
}
```

Knappens tekst sammenlignes med `data-type` på hvert kort. Kort af en anden type får `hidden`. `aria-pressed` fortæller skærmlæsere, hvilken knap der er valgt.

Resten virker uden JavaScript:

- **År i Arkiv:** årene er links til `#aar-2025`. På mobil viser CSS `:target` kun det valgte år.
- **Mobilmenu og FAQ:** `<details>` og `<summary>` åbner og lukker af sig selv.
- **Formularen:** Netlify modtager den med `data-netlify="true"`. Et skjult felt (`netlify-honeypot`) fanger spam.

## CSS

CSS er skrevet mobil først. Grundreglerne gælder mobil, og `@media (min-width: 1024px)` tilføjer desktop. `global.css` importerer filerne i denne rækkefølge:

| Fil                      | Indhold                                                        |
| ------------------------ | -------------------------------------------------------------- |
| `0-skrifttyper.css`      | `@font-face` for DM Mono og Work Sans                          |
| `1-tokens.css`           | Variabler: farver, afstande, skrifter                          |
| `2-grundlag.css`         | Nulstilling, fokus, `hidden`, reduceret bevægelse              |
| `3-tekst.css`            | Tekststile: H1, H2, H3, citat, intro, brødtekst, etiket        |
| `4-layout.css`           | `.ramme` (margener), afstand mellem sektioner, gitter, sidetop |
| `5-billeder.css`         | Fotos og lysstriben, der glider over dem                       |
| `6-knapper-og-links.css` | Knapper, links, brødkrumme og gløden ved hover                 |
| `7-elementer.css`        | Sektionslabel, tabel og SOLGT-tag                              |
| `8-filtre.css`           | Filtrene i Arkiv                                               |

Afstanden mellem sektioner sættes ét sted: `main > * + * { margin-top: var(--sektion); }`. Derfor ligger hver sektion direkte i `<main>`.

## Bevægelse

Al bevægelse er lavet med CSS (`transition` og `animation`).

| Varighed | Hvad                                                                                                                   |
| -------- | ---------------------------------------------------------------------------------------------------------------------- |
| 0,2 s    | Pilen i knapper rykker 4 px og pilen i NÆSTE 8 px ved hover. FAQ-plusset drejer til ×.                                 |
| 0,4 s    | Linjen over menu, filtre og footer og under NÆSTE og arkivkort vokser ud fra midten. Fotoet i et arkivkort zoomer 4 %. |
| 5–6 s    | En lille glød løber hen ad linjen på links og SE ARKIVET. Et bredt lys glider over SIG HEJ og over arkivkort.          |
| 24 s     | Lysstriben glider over de store fotos og venter 3 s, før den starter igen.                                             |

En linje vokser fra midten sådan:

```css
.header__nav a::before {
  transform: scaleX(0);
  transition: transform 0.4s ease-out;
}

.header__nav a:hover::before {
  transform: scaleX(1);
}
```

Hover gælder kun, hvor der er en mus (`@media (hover: hover)`). Har brugeren slået animationer fra i sit system, står alt stille (`prefers-reduced-motion`).

## Tilgængelighed

- Alle links og knapper er mindst 44 px høje på mobil (WCAG 2.2 kræver mindst 24 px).
- Hvor et link ikke må se større ud, har det en usynlig trykflade 10 px over og under (`.link::before`).
- Al tekst har en kontrast på mindst 11,9:1 mod baggrunden (WCAG AA kræver 4,5:1).
- Alle fotos har en alt-tekst.

## Git og samarbejde

- Hver opgave laves på sin egen branch, fx `arkiv-vaerk-journal-faq` eller `hover-og-lys`.
- Branchen merges ind i `main` med en pull request på GitHub.
- Hver commit beskriver én ændring, fx "Værksider med getStaticPaths".

## Deployment

Sitet ligger på Netlify, som bygger og publicerer det automatisk ved hvert push til `main`.

- Build command: `npm run build`
- Publish directory: `dist`

## Udviklet af

- Daria
- Mona
- Sebastian
