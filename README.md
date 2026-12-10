# Blyant

Blyant er et håndtegnet designsystem for presentasjoner, nettsider, apper og dokumenter. Det lar deg sette rammer, innhold og flyt med blyant før noen bestemmer seg for farger og merkevare. Alt er bygget slik at skisse-laget kan byttes ut med et ferdig design uten å røre strukturen.

Den samme blyanten tegner også spill og 3D: en three.js-shader, blyant over et ferdig bilde, en malepensel med oljemaling og en rigg for 2D-spill. Se [Spill, 3D og maling](#spill-3d-og-maling).

![Presentasjonsmalen i Papir og Kull](docs/presentasjonsmal.png)

**Se den i bruk: <https://phareim.github.io/blyant/>** – skissene der lenker til nettside, dokument, presentasjon, grafer, tegneserieruter, former, system og et hex-spill.

## Presentasjoner

Blyant er en ferdig presentasjonsmal for PowerPoint, med samme versjon som pakken: [blyant.potx](https://cdn.jsdelivr.net/npm/blyant@0.14.0/dist/blyant.potx) er malen, med seksten oppsett i både Papir og Kull, og [blyant-eksempel.pptx](https://cdn.jsdelivr.net/npm/blyant@0.14.0/dist/blyant-eksempel.pptx) viser oppsettene fylt ut. Installer Caveat, Architects Daughter og Cutive Mono først.

- **Med Claude:** skillen `skills/blyant-presentasjon/` lar deg snakke deg gjennom en presentasjon, eksportere den til malen og jobbe videre i PowerPoint. Zip-fila for opplasting i Claude (Customize → Skills) ligger på <https://phareim.github.io/blyant/blyant-presentasjon.zip>.
- **Selv i PowerPoint:** åpne `blyant.potx` og velg oppsett under «Nytt lysbilde».
- **I nettleseren:** `.b-slide` er en 16:9-ramme med de samme delene (`.b-slide__kicker`, `.b-slide__title`, `.b-slide__body`, `.b-slide__foot`). Se `docs/komponenter/Slide.md`.

Oppsettene, plassholderne og et eksempel med `python-pptx` står i [docs/presentasjonsmal.md](docs/presentasjonsmal.md).

## Kom i gang

Lenk inn stilarket og skriptet, og sett `b-page` på `body`. Blyant ligger på npm, så du kan lenke til en fast versjon på jsDelivr:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/blyant@0.14.0/dist/blyant.css">
<script src="https://cdn.jsdelivr.net/npm/blyant@0.14.0/dist/blyant.js"></script>

<body class="b-page">
  <h1>Skisseboka</h1>
  <p>Sett rammene først. <mark>Pynten kommer etterpå.</mark></p>
  <button class="b-btn b-btn--primary">Lagre</button>
  <div id="graf"></div>
  <script>
    Blyant.ink(document);   // tegner blyantstreker rundt knapper, felt og bokser
    Blyant.chart.bar(document.getElementById("graf"), {
      title: "Hopp per runde",
      categories: ["R1", "R2", "R3"],
      series: [{ name: "Hopp", values: [14, 22, 19] }]
    });
  </script>
</body>
```

Andre måter å hente filene på:

- `npm install blyant`, og importer `blyant/dist/blyant.css` og `blyant/dist/blyant.js` i byggeverktøyet ditt. Typene ligger i `src/blyant.d.ts`.
- Siste versjon fra `main`, uten fast versjon: `https://phareim.github.io/blyant/dist/blyant.css` og `…/dist/blyant.js`. Greit til skisser, men den endrer seg uten varsel.

Skal du bruke 3D (`Sketch3D`, `HexBoard`), lenk inn three r147 før `blyant.js`: `<script src="https://cdn.jsdelivr.net/npm/three@0.147.0/build/three.min.js"></script>`.

## Flater

- **Nettside:** `.b-page` på `body` gir papir, korn og prosa-stiler for vanlige HTML-elementer. Bruk `.b-nav`, `.b-btn`, `.b-field`, `.b-box`, `.b-table`, `.b-ph` for bilder som ikke finnes ennå.
- **Dokument:** vanlig HTML inne i `.b-prose`. `<mark>` er tusj, `.b-scribble` er margnotat, `.b-callout` er en tegnet ramme rundt et poeng.
- **Presentasjon:** `.b-slide` er en 16:9-ramme som skalerer alt etter bredden (container-enheter). Bruk `.b-slide__kicker`, `.b-slide__title`, `.b-slide__body`, `.b-slide__foot`. Skal presentasjonen lages i PowerPoint, bruk malen `dist/blyant.potx`: de samme delene som oppsett, i Papir og Kull. Se [Presentasjoner](#presentasjoner).
- **Blogg og notater:** `.b-entries` lister innleggene på forsiden, og hvert innlegg er en `<article class="b-prose b-flow">` med `.b-meta` under tittelen. Fotnoter blir margnotater med `.b-sidenote` (legg `.b-sidenotes` på artikkelen). Er lista kort eller tom, sier en `.b-empty` med en liten tegning fra det. [phareim.md](https://phareim.md) er satt slik.
- **Skriveapp og verktøy:** `.b-editor` er flaten du skriver på, `.b-menu` er lappen med valg (kommandopalett, forslag, innstillinger), `.b-toast` er beskjeden som ligger oppå et øyeblikk, `.b-sheet` er arket over siden for én kort oppgave (publisere, velge, bekrefte), midt på på en bred skjerm og nederst på en telefon, og `.b-entries--compact` lister dokumentene med én linje hver. `.b-input--line` er et filter uten boks. [write.phareim.no](https://write.phareim.no) er satt slik. `.b-toolbar` er paletten med verktøy på et lerret eller en tavle: ikonknapper, og en kompakt rad med farge, tykkelse og tekstvalg for verktøyet som er i bruk.
- **Gjøremål:** `.b-checklist` er lista: en rute å krysse av i, saken og et kort notat til høyre. `.b-tabs` over lista filtrerer den, og `.b-input--line` tar imot en ny sak. `.b-checklist__desc` gir en rad en myk linje til, og en `<button>` som tittel gjør lista til en plukkliste. [do.phareim.no](https://do.phareim.no) er satt slik.
- **Samtale og kommentarer:** `.b-thread` er samtalen mellom leseren og én annen, i ren tekst: hvem, når og teksten. Leserens egne kommentarer står inn fra venstre på en lapp, den andre skriver rett på arket. `--pending` viser tre blyantprikker mens svaret kommer, `--failed` et ✗ og «Prøv igjen». `.b-thread__form` er feltet og knappen under. Den passer like godt i en bred spalte under et dokument som i et sidepanel på 320 px.
- **Lenker og lesing:** `.b-linkcard` er kortet for en lenke eller en artikkel: bilde, nettsted, tittel, beskrivelse og en fot med valg som «Legg i Reader», eller en myk linje om hvor kortet kommer fra (`.b-linkcard__from`). `.b-linkcard--compact` er uten bilde, til lister, og `.b-linkcard--row` har et lite bilde til venstre. Til lenker limt inn på en tavle og til lister i en leser.
- **Dashbord og rapport:** en rad `Blyant.chart.stat` øverst, ett filter-rad over grafene, og grafer i `.b-box`-kort med en «Vis tabell»-knapp.
- **Tegneserie og storyboard:** `Blyant.frames` på en flate med fast sideforhold, innhold i `rute.body`.
- **Spill:** `Blyant.Sketch3D` eller `Blyant.HexBoard` i et `.b-canvas`, HUD i vanlige komponenter oppå. Et 2D-spill av egne tegninger og blyantformer beskrives for `Blyant.Game2D`, som har HUD og skjermbilder selv. Et 2D-spill som tegner på eget lerret, får blyanten med `Blyant.Sketch2D`.
- **Maleri og tegneflate:** et lerret der hvert strøk males med `Blyant.Paint` på et vått lag og legges over bildet. Verktøyene ligger i en `.b-toolbar`.

## Prinsipper

- **Skisse først, stil etterpå.** Bruk Blyant til å bestemme *hva* som skal være på flaten og *hvordan* det henger sammen. Ikke bruk tid på pynt.
- **Grafitt bærer alt.** Svart, hvitt og gråtoner gjør nesten hele jobben. Farge er en effekt du legger på det ene leseren eller spilleren skal finne.
- **Én blyant overalt.** Den samme skjelvende streken brukes i HTML, i SVG og i 3D. Ingen flate får en annen hånd.
- **Gjentakbar uro.** Hver strek har et frø. Samme element tegnes likt hver gang, så skissen står stille mellom oppdateringer.

## Tre lag

| Lag | Hva | Hvor | Endres når designet kommer? |
| --- | --- | --- | --- |
| Struktur | `.b-*`-klasser, layout, tilstander, HTML | `src/blyant.css` del 2–6, markup | Nei |
| Skall | `--b-*`-variabler: font, strek, hjørner, skjelving, papirkorn | `src/blyant.css` del 1 | Ja, det er dette du bytter |
| Effekt | `dust-*`, `marker` | `tokens.json` | Sjelden |

Skisse-skallet er standard og står på egne ben. Når et ekte design skal på, skriver du ett nytt skall og setter `data-skin` på `<html>` (eller på en del av siden). `src/blyant.css` har et nøytralt `clean`-skall du kan kopiere fra:

```css
[data-skin="merkevare"] {
  --b-display: "Din Display", sans-serif;
  --b-body: "Din Tekst", sans-serif;
  --b-note: "Din Tekst", sans-serif;
  --b-radius: 6px;
  --b-radius-sm: 4px;
  --b-border: 1px;
  --b-inked-border: var(--line);   /* vanlig CSS-kant i stedet for blyantstrek */
  --b-ink-svg: none;               /* skjul blyantstrekene */
  --b-wobble: 0;                   /* 3D-shaderen tegner med linjal */
  --b-tilt: 0deg;
  --b-grain-img: none;
}
```

Bytt så fargetokenene hvis merkevaren trenger det. Klassene i markupen står urørt.

## Farger

- Sett sider og lerret på `paper`. Legg kort, notater og kodeblokker på `paper-2`. Bruk `paper-3` for valgt, trykket ned eller spor.
- Skriv tekst i `ink` (alias for `graphite-900`). Bruk `ink-soft` for metadata og hjelpetekst, men bare på `paper` og `paper-2`.
- Tegn kanter og figurer i `line` (`graphite-700`). Rutenett og hjelpelinjer er `line-faint`.
- De seks støvete fargene `dust-red`, `dust-orange`, `dust-yellow`, `dust-green`, `dust-blue` og `dust-purple` er fargeblyanter. Bruk dem til fyll, skravur, ikoner og steiner i spill. Aldri som brødtekst.
- Bruk `marker` som gul overstrykningstusj: bak et ord (`<mark>`), på valgt hex, på én knapp per visning. Tekst oppå tusjen er `on-marker`.
- Status bærer alltid et ord eller tegn i tillegg til fargen: «✗ Feil» i `dust-red`, «Klar» med prikk i `dust-green`.
- Maks to effektfarger synlige samtidig, pluss tusjen. Hvis alt er farget, er ingenting markert.

Temaene heter **Papir** (lyst) og **Kull** (mørkt). I Kull blir blyanten kritt: streker og tekst lyse på mørkt ark, og fargene løftes litt så de holder 3:1 mot `paper`.

## Typografi

- **Caveat** for overskrifter og tekst: rask, levende håndskrift. Lav x-høyde, så tekst settes større enn vanlig: brødtekst `t-body` er 20px.
- **Architects Daughter** for notater i margen (`t-note`, `.b-scribble`) og etiketter med store bokstaver (`t-label`, `.b-label`, tabellhoder, feltnavn). Den tynne, trykte streken gir arkitekt-følelse.
- **Cutive Mono** for kode, taster og tall i kolonner (`t-code`).
- Stilene: `t-display` (én per side), `t-h1`, `t-h2`, `t-h3`, `t-lead`, `t-body`, `t-small`, `t-label`, `t-note`, `t-code`.
- Overskrifter i Caveat 500. Ikke fet Architects Daughter: den har bare én vekt.
- Architects Daughter tegner liten «å» uten ring. Bruk den til etiketter i store bokstaver og korte notater uten å. Løpende norsk tekst, også bildetekster og margnotater, settes i Caveat.
- Skriv kort og vanlig norsk. Sentence case i titler («Slik bygger du en hex-verden»), verb først på knapper («Meld meg på», «Legg ut steinene igjen»). Ingen emoji.

Fonten lastes fra Google Fonts:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;500;600;700&family=Architects+Daughter&family=Cutive+Mono&display=swap">
```

`dist/blyant.css` henter fontene selv med `@import`. Skal siden virke uten nett, eller vil du ikke hente noe fra Google, bruker du `dist/blyant-core.css` og leverer de tre fontene selv, for eksempel fra `@fontsource/caveat`, `@fontsource/architects-daughter` og `@fontsource/cutive-mono`.

## Strek og former

- Strektykkelser: `stroke-hair` for skravur og hjelpelinjer, `stroke-pencil` som standard, `stroke-bold` for valgt og fokus.
- Skjelving: `wobble-low` for små kontroller, `wobble-mid` som standard, `wobble-high` for løse kruseduller. Et skall med `--b-wobble: 0` tegner med linjal.
- Tegn i SVG med `Blyant.rough`: `line`, `rect`, `circle`, `ellipse`, `hex`, `poly`, `arrow`, `hatch` (skravur), `scribble`. Funksjonene gir tilbake en `d`-streng. `Blyant.figure(svg, [...])` tegner en hel figur med fargeblyant-fyll.
- Hver strek tegnes to ganger med litt ulik bue og overheng. Det er dette som gjør den håndtegnet. Ikke legg på `stroke-dasharray` for å få skisse-preg.
- Grafittkornet er et SVG-filter som `Blyant.draw` legger på hver strek. Filterområdet følger streken, for Safari og alle nettlesere på iPhone tegner ingenting når et filterområde er større enn 4096 × 4096 skjermpiksler. En enkelt strek som er større enn omtrent 1300 × 1300 px, tegnes uten korn, men den tegnes alltid. `Blyant.ink`, `Blyant.figure` og `Blyant.frames` deler store omriss i én strek per side, så de beholder kornet. Tegner du i en SVG som er forstørret (zoom på en tavle), gjelder grensen i skjermpiksler: slå av kornet med `{ grain: false }` når forstørrelsen er stor.
- Komponenter med kant (`.b-btn`, `.b-input`, `.b-box`, `.b-tag`, `.b-kbd`, `.b-ph`, `.b-slide`, `.b-menu`, `.b-toast`, `.b-sheet`, `.b-toolbar`, `.b-linkcard`, valgt `.b-tab`) får ekte blyantstrek når du kaller `Blyant.ink(rot)`. Uten JavaScript faller de tilbake til CSS-kant med skjeve hjørner. Legg `data-ink="box|circle|underline|strike|hex|cross"` på et hvilket som helst element for å tegne rundt det.
- I en side som et rammeverk tegner på nytt (Vue, React), kaller du `Blyant.watch(rot)` én gang i stedet for `Blyant.ink`. Da får nye komponenter streken sin av seg selv, og en fane som ikke lenger er valgt, mister den. Last `blyant.js` bare i nettleseren, ikke på serveren.
- Notatlapper står litt skjevt (`--b-tilt`), og teipen sitter litt ulikt på hver lapp (`Blyant.ink`, eller `--b-tape-x`, `--b-tape-y`, `--b-tape-tilt`). Ingenting annet roteres.

## Grafer

`Blyant.chart` tegner grafer med samme blyant: `line`, `bar` (loddrett, vannrett, stablet), `scatter`, `segments` (del av helhet), `stat` (nøkkeltall) og `spark` (trendlinje). Gi grafen en tom boks og dataene; den fyller bredden og tegner seg på nytt ved ny størrelse.

```js
Blyant.chart.line(el, {
  title: "Spillere per dag",
  x: ["3.11", "4.11", "5.11"],
  series: [{ name: "Hex-flaten", values: [140, 162, 171] }, { name: "Myra", values: [90, 88, 97] }]
});
```

- Seriene får `chart-1` til `chart-6` i fast rekkefølge: blå, oransje, lilla, grønn, gul, rød. Rekkefølgen er testet for fargesvakhet og normalt syn i både Papir og Kull. Gi en serie `color: "--chart-3"` for å holde fargen når et filter fjerner andre serier.
- `chart-*` er fargeblyant trykket hardt, med mer farge enn `dust-*`. Bruk `dust-*` til illustrasjon og spill, `chart-*` til data.
- Flere enn seks serier blir «Andre» eller flere små grafer, aldri en sjuende farge. Punktdiagram tar høyst tre serier.
- Én akse per graf. To mål med ulik skala blir to grafer.
- Rutenett er hårfine `line-faint`-streker; grunnlinjen er `line`. Tekst og tall står i `ink` og `ink-soft`, aldri i seriefargen.
- Legende for to eller flere serier, direkte etiketter bare der historien er: linjeenden, toppen, den uthevede stolpen.
- `highlight` legger tusj bak én kategori og graner ut resten. Bruk det når grafen har ett poeng.
- Hver graf har verktøytips på hover og tastatur (piltaster når grafen har fokus) og en tabell: `chart.table(true)`. Verktøytipset er aldri eneste vei til et tall.
- Eksempeldata merkes som eksempeldata i undertittel eller etikett.

## Tegneserieruter

`Blyant.frames` fyller en vilkårlig flate med et vilkårlig antall tegneserieruter. `geometry` går fra 0 (rolig rutenett) til 1 (skjeve kutt, diagonaler og en rute lagt oppå de andre).

![Sju ruter med geometri 0,8](docs/ruter.png)

```js
var side = Blyant.frames(el, {
  count: 7, geometry: 0.8, seed: 4,
  render: function (rute, i) { rute.body.textContent = "Rute " + (i + 1); }
});
side.update({ count: 9 });
```

- Gi flaten en høyde (`height` eller `aspect-ratio`). Siden legges ut på nytt når størrelsen endrer seg, og samme `seed` gir samme side.
- Legg innhold i `rute.body`, det største rette rektangelet i ruta. Bakgrunn og skravur går i `rute.el`, som er klippet til hele polygonet.
- Rutene ligger i leserekkefølge i DOM-en.
- `Blyant.frames.layout(w, h, opts)` gir bare polygonene, til canvas eller three.js.

Se `docs/komponenter/Frames.md`.

## Ikoner

Blyant har ingen ikonfont. Tegn små ikoner med `Blyant.figure` i en 64×64 `viewBox` med `stroke-pencil`, eller bruk Unicode-piler (← → ↑ ↓ ↳) i teksten. Hold ikoner i `ink`, med høyst én effektfarge som fyll.

## Tilgjengelighet

- Fokus er en solid ring i `focus`, 2,5px, 3px utenfor kanten. Minst 3:1 på alle papirflater i begge temaer.
- `ink` holder 11:1 eller bedre mot alle papir-tokens. `ink-soft` holder 4,5:1 mot `paper` og `paper-2`, men ikke mot `paper-3` i Papir.
- Effektfargene er for fyll og streker. `dust-blue` er under 3:1 på `paper-2` i Papir og må aldri bære mening alene der.
- Animasjon (hopp, kokende strek, hover) respekterer `prefers-reduced-motion`.

## Spill, 3D og maling

Blyanten stopper ikke ved papiret. Den samme skjelvende streken tegner en three.js-scene, et ferdig bilde og et 2D-spill av egne tegninger, og ved siden av den ligger en malepensel med oljemaling. Alt følger Papir og Kull.

![Hex-skisse](docs/hex-skisse.png)

### 3D

`Blyant.Sketch3D` er en three.js-renderer (r147, UMD) med et etterarbeid som tegner hele scenen med blyant:

1. Normaler og dybde blir kontur. Konturen tegnes to ganger med skjelving, som resten av systemet.
2. Lys blir skravur: én retning på halvskygge, kryss-skravur i skygge, tre retninger i mørkeste skygge.
3. Fargen på materialet blir fargeblyant med papirkorn. Hvite og grå materialer blir grafitt.
4. Papir og blyant hentes fra `--paper` og `--graphite-900`, så scenen følger Papir og Kull automatisk.

```js
const sketch = new Blyant.Sketch3D(el, { fov: 32 });
const box = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), sketch.mat("--dust-blue"));
sketch.add(box);
sketch.start((dt) => { box.rotation.y += dt; });
```

- Bruk `sketch.mat(farge)` for alle meshes. Farge kan være et token (`"--dust-red"`), hex eller CSS-farge. `{ light: 0.1 }` gir fast mørk skravur, nyttig for skygger.
- Flate flater gir skarpe kanter. Kall `geometry.toNonIndexed(); geometry.computeVertexNormals()` på prismer og lav-poly figurer.
- La det være litt luft mellom like høye flater (for eksempel 93 % størrelse på hexer). Da finner shaderen kanten.
- `set({ lineWidth, hatchGap, hatch, boil })` justerer streken. `boil: true` lar streken «koke» seks ganger i sekundet. Slå det av ved `prefers-reduced-motion`.

**Fra Blender:** modeller med enkle, flate flater og navngi materialene etter tokens (`dust-red`, `marker`). Eksporter som glTF 2.0 (.glb) med normaler, last inn med `THREE.GLTFLoader` og bytt hvert materiale til `sketch.mat("--" + material.name)`. Grease Pencil og Line Art i Blender passer til stillbilder. For alt som skal kjøre i nettleseren bruker du shaderen.

`Blyant.HexBoard` er en ferdig hex-verden bygget på Sketch3D: terreng, trær, steiner, vann, seks fargesteiner og en figur som hopper. Piltaster snur og hopper, Q E A D Z C hopper direkte, klikk går dit hex for hex. `Blyant.hexgrid` har den aksiale matematikken (`toXZ`, `dist`, `ring`, `path`).

### Blyanten over et bilde

`Blyant.Sketch2D` tegner et ferdig bilde om til skisse: et lerret fra et spill, pikselkunst, et foto. Det er samme hånd som i 3D, uten three.js:

1. Kanten mellom to farger blir kontur, tegnet to ganger med skjelving.
2. Lys blir skravur. Gi et lyskart ved siden av bildet, eller la blyanten lese bildets egen lyshet.
3. Farge blir fargeblyant med papirkorn. Grå flater blir grafitt.
4. I Kull er blyanten kritt: det lyse tegnes, det mørke er arket.

```js
const pencil = new Blyant.Sketch2D({ grid: 16 });          // rutepapir, én rute per flis
pencil.render(spillLerret, { pixel: 4, light: lyskart, origin: [kamera.x, kamera.y] });
ctx.drawImage(pencil.canvas, 0, 0);
```

- `pixel` er skjermpiksler per kildepiksel. `origin` er utsnittets plass i verden: da står streken stille når kameraet går.
- `set({ lineWidth, detail, hatchGap, shade, colour, exposure, grid, boil })` justerer hånda. `exposure: 2` løfter en nattscene så arket får stå bart.
- `mix` i `render` lar skissen komme fram over bildet, til en overgang.
- Uten WebGL (`pencil.ok` er `false`) legges bildet lett på arket.

### Malepenselen

`Blyant.Paint` er en pensel med oljemaling: tykk, dekkende maling med riller etter busten, rygger som fanger lyset og en skygge under kanten. Går penselen tom, fester malingen seg bare på trådene i lerretet, og dras et strøk gjennom våt maling, blir fargen med. Rent canvas 2D, og samme frø og punkter gir samme piksler, så et lagret strøk kan males opp igjen.

```js
const strøk = new Blyant.Paint.Stroke(vått, { color: "#c9463d", width: 28, seed: 7, pick: fargenPåBildet });
lerret.onpointermove = e => strøk.add({ x: e.offsetX, y: e.offsetY, p: e.pressure });
lerret.onpointerup = () => { strøk.end(); bilde.drawImage(vått.canvas, 0, 0); };   // og tøm det våte laget
```

- Mal hvert strøk på et eget, gjennomsiktig lag (det våte laget), og legg laget over bildet når strøket er ferdig. Skyggen ligger under malingen og ryggene oppå, og det går bare slik.
- `pick(x, y)` sier hvilken farge som ligger på bildet der penselen går, så fargene dras med. Lagre `strøk.picked` sammen med punktene, og gi dem tilbake som `picked` når strøket males opp igjen.
- `Blyant.Paint.fill(ctx, ringer, { color })` dekker en lukket form med penselstrøk, `Blyant.Paint.weave` tegner lerretet, og `Blyant.Paint.hand` gir en punktliste trykket til en hånd.
- Malepenselen er for bilder, ikke for kontroller: knapper, rammer og tekst er fortsatt blyant. Lerretet er lyst og varmt, også i Kull.

Se `docs/komponenter/Paint.md`.

### 2D-spill

`Blyant.Game2D` er en rigg for 2D-spill. Et spill er en beskrivelse, ikke kode: hva slags spill det er, hva som finnes i verden og hva som skal til for å vinne. Riggen kjører den, med fysikk, kamera, poeng, liv, skjermbilder, lyd og styring med taster, mus og fingre. Figurene er egne tegninger eller innebygde former tegnet med blyant og fargeblyant.

```js
const spill = new Blyant.Game2D(el, {
  kind: "platform",                                   // platform, topdown, catch, runner eller fly
  sprites: { katt: { image: tegningen } },            // et lerret eller et bilde med gjennomsiktig bakgrunn
  things: [
    { role: "player", sprite: "katt", x: 120, y: 570 },
    { role: "solid", x: 700, y: 470, w: 240, h: 40 },
    { role: "collect", sprite: "star", x: 700, y: 400 },
    { role: "hazard", sprite: "slime", x: 1000, y: 580, move: "patrol", range: 220 },
    { role: "goal", sprite: "flag", x: 2200, y: 555 }
  ]
});
```

- Fem slag spill: `platform` (hopp sett fra siden), `topdown` (sett ovenfra), `catch` (fang det som faller), `runner` (løp og hopp) og `fly` (flaks).
- Riggen tåler alt: tall klemmes, ukjente verdier får en standard, og det er alltid én spiller. Derfor kan en beskrivelse komme fra et skjema, en fil eller en språkmodell. `Blyant.Game2D.clean(spec)` viser hva riggen ville kjørt.
- `x` og `y` er midten av tingen, `y` går nedover, og bakken er 80 enheter tykk. Et hopp når omtrent 225 enheter opp.
- Kall `spill.destroy()` når visningen forlates. `spill.on("win" | "lose" | "score" | "hurt" | "start", fn)` forteller hva som skjer.

Se `docs/komponenter/Game2D.md` for hele beskrivelsen og de 29 formene.

## Filer og bygg

| Fil | Hva |
| --- | --- |
| `dist/blyant.css` | Fonter, tokens og alle komponenter i én fil |
| `dist/blyant-core.css` | Det samme uten `@import` av fontene, for sider som leverer fontene selv (se Typografi) |
| `dist/tokens.css` | Bare tokens som CSS-variabler (Papir og Kull) |
| `dist/blyant.js` | `Blyant`: streker, `ink`, `figure`, `doodle`, `Sketch3D`, `Sketch2D`, `Paint`, `Game2D`, `HexBoard`, `hexgrid`, `chart` og `frames` |
| `dist/blyant.potx` | PowerPoint-malen: Papir og Kull, seksten oppsett i hvert. `dist/blyant-eksempel.pptx` viser dem fylt ut |
| `tokens.json` | Kilden til alle tokens |
| `src/` | Kildekoden; `src/blyant.d.ts` beskriver API-et |
| `docs/komponenter/` | Retningslinjer per komponent |
| `mal/` | Bygger PowerPoint-malen fra `tokens.json` og `Blyant.rough` (trenger Node). Se `docs/presentasjonsmal.md` |
| `examples/hex-skisse/` | Testflaten: en forside med oversikt over flatene og komponentene, og undersidene hex-spill, nettside, dokument, presentasjon, grafer, ruter, former og system |
| `skills/blyant-presentasjon/` | Skillen for presentasjoner: definisjonen fra en samtale, eksporten til `.pptx` (`lag_presentasjon.py`) og reglene for arbeid i PowerPoint |
| `skills/blyant/` | Skillen som gjør Blyant til standard-designsystemet for agenter, og som sier når nye elementer skal bygges inn her |
| `release.py` | Gir ut en ny versjon på npm |

Endrer du `tokens.json`, noe i `src/` eller noe i `mal/`, kjør `python3 build.py` for å bygge `dist/` og eksempelet på nytt, og commit resultatet. Siden på GitHub Pages bygges av en workflow (`.github/workflows/pages.yml`) ved hver push til `main`, så den er alltid i takt med kildekoden. Workflowen varsler hvis `dist/` i repoet er utdatert.

**Design System i Claude.** Blyant finnes også som en Design System-artefakt i Claude. Den bygges fra repoet med `python3 build.py --ds`, som legger filene i `build/ds/`: kodebunten fra `src/`, README-ene fra `docs/komponenter/`, forhåndsvisningene fra `designsystem/forhandsvisning/` og omslagsteksten fra `designsystem/README.md`. En ny komponent trenger alle tre: navnet i `@ds-bundle`-linja øverst i `src/blyant.js`, en `.md` og en forhåndsvisning. Bygget stopper hvis de ikke stemmer. Se `AGENTS.md` for hvordan artefakten publiseres.

**Ny versjon på npm.** Hver endring i `src/`, `tokens.json` eller `mal/` gir en ny versjon, og PowerPoint-malen får den samme. Kjør `python3 release.py patch` for rettelser og `python3 release.py minor` for nye komponenter og endret API. Skriptet øker versjonen i `package.json` og i jsDelivr-lenkene over, bygger, committer, tagger og pusher, og venter til npm har versjonen. Workflowen `.github/workflows/npm.yml` bygger og publiserer pakken når taggen kommer. Den trenger hemmeligheten `NPM_TOKEN` i repoet.

Designsystemet finnes også som artefakt i Claude: <https://claude.ai/artifact/PHdDmrVn92a3Ly1Vx4398B>. Testflaten er artefakten [Blyant skissebok](https://claude.ai/artifact/Eh4C4o74E2GKVp1y14DbMs): forsiden gir oversikt over flatene som skisser (nettside, dokument, presentasjon, grafer, tegneserieruter, former, system og hex-spillet) og hver komponent som en liten prøve.

## Lisens

MIT, se [LICENSE](LICENSE). Fontene Caveat, Architects Daughter og Cutive Mono hentes fra Google Fonts og har SIL Open Font License.
