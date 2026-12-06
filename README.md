# KD Grond-, water- en wegenbouw (2022) — Interactieve MBO Micro-Oefengames

Interactieve, praktijkgerichte micro-oefeningen voor het Nederlands MBO in de huisstijl van **MBO College Westpoort (ROC van Amsterdam)**. Alle bestanden zijn **100% zelfstandige HTML-bestanden** (Tailwind CSS via CDN + inline SVG + inline vanilla JavaScript, zonder externe afbeeldingen of bouwstappen) en zijn direct inzetbaar op laptop, iPad/tablet en in **Canvas LMS**.

## Kwalificatiedossier & Profielen

- **Instelling**: MBO College Westpoort (ROC van Amsterdam)
- **Kwalificatiedossier mbo**: Grond-, water- en wegenbouw (`Crebonr. 23303`, versie *Gewijzigd 2022*)
- **Opleidingsdomein**: Bouw en infra (`Crebonr. 79000`, gevalideerd `09-09-2021`)
- **Doelgroep & profielen**:
  - Gemeenschappelijk basisdeel `B1-K1` (*Basis gww-werk uitvoeren*)
  - `P3` **Opperman bestratingen** (MBO niveau 2, Crebonr. `25754`)
  - `P4` **Straatmaker** (MBO niveau 3, Crebonr. `25755`)
  - `P5` **Vakman gww** (MBO niveau 2, Crebonr. `25756`)
  - `P6` **Allround vakman gww** (MBO niveau 3, Crebonr. `25750`)

## Overzicht van de 7 HTML-bestanden

**Live GitHub Pages basis-URL**:  
`https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/`

| # | Bestand | Type | Niveau | Gekoppelde KD-werkprocessen | Live URL (Canvas `?embed=true`) |
|---|---|---|---|---|---|
| 0 | `index.html` | Totaalbestand (keuzemenu + alle 6 oefeningen) | Basis t/m Examen | Integraal `B1-K1`, `P3/P4-K1`, `P5/P6-K1`, `P6-K2-W2` | [`index.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/index.html?embed=true) |
| 1 | `oefening-1-verkeersafzetting.html` | Los, vergrendeld bestand | Basis | `B1-K1-W1`, `B1-K1-W6` | [`oefening-1-verkeersafzetting.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-1-verkeersafzetting.html?embed=true) |
| 2 | `oefening-2-klic-proefsleuf.html` | Los, vergrendeld bestand | Basis+ | `B1-K1-W4` | [`oefening-2-klic-proefsleuf.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-2-klic-proefsleuf.html?embed=true) |
| 3 | `oefening-3-maatvoeren-waterpassen.html` | Los, vergrendeld bestand | Gevorderd | `B1-K1-W3`, `P5-K1-W2`, `P6-K1-W3` | [`oefening-3-maatvoeren-waterpassen.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-3-maatvoeren-waterpassen.html?embed=true) |
| 4 | `oefening-4-sleufveiligheid-riool.html` | Los, vergrendeld bestand | Gevorderd | `P5-K1-W2`, `P5-K1-W3`, `P6-K1-W1`, `P6-K1-W3`, `P6-K1-W4` | [`oefening-4-sleufveiligheid-riool.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-4-sleufveiligheid-riool.html?embed=true) |
| 5 | `oefening-5-wegfundering-bestrating.html` | Los, vergrendeld bestand | Gevorderd+ | `P5-K1-W1`, `P6-K1-W2`, `B1-K1-W5`, `P3/P4-K1-W1`, `P3/P4-K1-W2`, `P5-K1-W3`, `P6-K1-W4` | [`oefening-5-wegfundering-bestrating.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-5-wegfundering-bestrating.html?embed=true) |
| 6 | `oefening-6-praktijkexamen-inspectie.html` | Los, vergrendeld praktijkexamen (≥ 80% + PDF-certificaat) | Praktijkexamen | Integraal `B1-K1-W1` t/m `W6`, `P5/P6-K1`, `P6-K2-W2` | [`oefening-6-praktijkexamen-inspectie.html`](https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-6-praktijkexamen-inspectie.html?embed=true) |

> **Vergrendelde losse bestanden**: `oefening-1-*.html` t/m `oefening-6-*.html` bevatten géén navigatie naar `index.html` of andere oefeningen, zodat elke oefening afzonderlijk in een Canvas-module kan worden aangeboden.

## Gebruik in Canvas LMS (`?embed=true`)

Alle 7 bestanden detecteren automatisch zowel de URL-parameter `?embed=true` als plaatsing binnen een `<iframe>` (`window.self !== window.top`). In embed-modus worden de footer en overbodige buitenmarges automatisch verborgen, terwijl de voortgangschecklist, foutenteller, knop **Opnieuw**, geluidsregelaar en (bij Oefening 6) het praktijkcertificaat volledig beschikbaar blijven.

Voorbeeld Canvas `<iframe>`-embedcode (plakken via de HTML-editor `</>` in Canvas; zonder `sandbox`-attribuut zodat **Printen / Opslaan als PDF** in Oefening 6 niet wordt geblokkeerd):

```html
<iframe
  src="https://meuwsene-rocva.github.io/KD-Grond-water-en-wegenbouw-2022/oefening-1-verkeersafzetting.html?embed=true"
  title="Oefening 1 — Verkeersafzetting langs de weg inrichten — MBO College Westpoort"
  width="100%"
  height="860"
  style="border: 0; border-radius: 12px; width: 100%; display: block;"
  loading="lazy"
  allowfullscreen>
</iframe>
```

Aanbevolen hoogtes: `860` voor Oefening 1 t/m 5, `920` voor `index.html` en `940` voor Oefening 6 (Praktijkexamen met certificaat).

- **Deep-linking & voortgang in `index.html`**: het totaalbestand ondersteunt directe links naar een specifieke oefening via `?oefening=1` t/m `?oefening=6` (ook te combineren met `&embed=true`, bijv. `index.html?oefening=6&embed=true`) en toont per oefening live voortgangs- en scorebadges (`localStorage` met automatische geheugen-fallback in strikte iframe-omgevingen).

## Didactische & Technische Kenmerken

- **Actief handelen in realistische werkplek-SVG's**: Tik-en-Plaats (*Select-then-Place*) en directe interactie op de werksituatie — geen drag-and-drop-problemen op iPad en geen essentiële informatie verborgen achter mouse-hover.
- **Directe vakfeedback volgens actuele Nederlandse normen**: `CROW 96b` (incl. fluorescerend oranje-rode signaalkleding), `WIBON` / `CROW 500` / `CROW 400`, `NAP` / waterpassen, Arbo sleufveiligheid & `RWA`/`DWA`, `RAW` / `CROW 324`.
- **Praktijkexamen & bewijslast**: Oefening 6 ontgrendelt bij een score van **≥ 80%** een printklaar A4-praktijkcertificaat met het logo van MBO College Westpoort, invulveld voor de studentnaam en **Printen / Opslaan als PDF**.
