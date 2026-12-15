# SPEKTRUM

2. semester – Eksamensprojekt  
Multimediedesigner | Erhvervsakademi København | 2026

## Om projektet

Dette er et eksamensprojekt, SPEKTRUM er et eksamensprojekt, hvor vi har udviklet visuel identitet, hjemmeside for et selvstændigt smykkebrand SPEKTRUM.

Hjemmesiden er et digitalt arkiv over Jonas' smykker. Alle smykker er solgt og står som inspiration. Sitet er bygget med Astro, mobil først, og indholdet hentes fra Supabase.
Brugeren kan:
se arkivet med alle smykker, sorteret efter år, og filtrere på type
klikke sig videre til en side for hvert smykke
læse journalen og filtrere indlæggene på år
læse om Jonas, processen og ofte stillede spørgsmål
skrive til Jonas i en formular

## Teknologier

Astro – statisk site med sider, layout og komponenter med props
HTML og CSS – semantisk struktur, mobil først, CSS delt i filer efter emne
JavaScript – kun til filtrene i Arkiv og Journal og til at hente forsidens smykker live
Supabase – database med smykker, indlæg og FAQ
Netlify – hosting, formular (Netlify Forms) og automatisk deploy fra GitHub
Git og GitHub – versionsstyring og samarbejde med branches og pull requests

## Installation og lokal udvikling

Projektet kræver Node.js og npm.

```bash
git clone https://github.com/spektrum-eksamen/spektrum.git
cd spektrum
npm install
npm run dev
```

Hjemmesiden kan herefter tilgås på http://localhost:4321.

## Kommandoer

| Kommando | Funktion |
| --- | --- |
| `npm run dev` | Starter udviklingsserveren |
| `npm run build` | Bygger hjemmesiden til produktion |
| `npm run preview` | Tester det færdige build lokalt |
| `npm run pageweight` | Måler sidevægten på alle sider efter build |
## Deployment

Projektet hostes på Netlify og er konfigureret med
Continuous Deployment gennem GitHub.

Ved push til main-branchen bygges og publiceres
hjemmesiden automatisk.

Build command: `npm run build`  
Publish directory: `dist`

## Links


Hjemmeside: https://spektrum-arkiv.netlify.app
GitHub: https://github.com/spektrum-eksamen/spektrum
Figma:https://www.figma.com/design/TSLH7XVcKmQPJm1VPQetZX/SPEKTRUM?node-id=490-123&t=x0JEW0CAYzkAiZsq-1

## Udviklet af

- Daria
- Mona 
- Sebastian
