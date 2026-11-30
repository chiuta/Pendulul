# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.2.1 · **Ultimum renovatum:** 2026-11-22

**Status:** stabilis · **Sine rete:** plene (simulatio tridimensionalis et pagina praesentationis nullas petitiones retis faciunt; editiones deponere interreti eget)

**Fabula sciential fictionis novem voluminum** ab Alexione, cum Claudio (Anthropic) conscripta.

Planeta inter tres stellas et foramen nigrum oscillat. In mundo sine industria civilitas paucas tantum fenestras habet, semper breviores, per quas rocheta pulveris pyrii orbitam attingere possunt. Tempus cuiusque penduli quattuor annis decrescit, et lector una cum personis numerat.

Linguae interfaciei: **Romanica**.

## Pagina praesentationis

[`docs/prezentare.html`](docs/prezentare.html) est pagina praesentationis ex uno tantum documento constans (Romanice scripta): tegumentum, summarium argumenti, novem volumina eorumque formae, nexus ad editiones deponendas et primum caput gratuitum (prologus et capita 1–2 voluminis primi, immutata). Nullas petitiones retis facit et JavaScript caret. Per `python3 scripts/build_prezentare.py` ex ipso textu repositorii generatur et exemplar esse potest ceteris libris seriei (tegumentum, summarium et caput gratuitum mutentur). Si GitHub Pages activatae sunt, ad `/prezentare.html` iuxta simulationem praebetur. Ab editione 2.2.0 simulatio hospitata (`docs/index.html`) ad eam ducit ex tabula “Strata et optiones” (“Pagina cărții”); documentum separatum `dist/pendulul-3d.html` tali nexu caret (nexus relativus ibi fractus esset), et pagina in cella PWA ad usum sine rete servatur.

## Quomodo legatur

Volumina **ordine, a primo ad nonum**, legenda sunt. Unumquodque formam diversam habet.

| Vol. | Titulus | Forma |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | fabula, capita brevia |
| 2 | [Patru voci](carte/02-patru-voci.md) | capita duplicia, “superne” et “inferne” |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | quinque voces et atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | fabula epistolaris, in 13 documentis |
| 5 | [Fanarele](carte/05-fanarele.md) | chronica ex nodis narrata |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | una scaena ex unoquoque pendulo |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | unus narrator |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | duae voces insolitae |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | ordine inversa narrata |

[Ductor lectoris](ghid/ghidul-cititorului.md) singulis voluminibus singulas partes habet, sine praedictione eventuum. Eum tantum usque ad volumen, ad quod pervenisti, lege; pars “Post volumen nonum” eventus praedicit.

## Editiones

| Forma | Documentum |
| --- | --- |
| EPUB (cum tegumento) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, forma A5, cum signis paginarum | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| Simulatio tridimensionalis + lector, unum documentum HTML, sine rete operatur | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Textus integer totius libri, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Si GitHub Pages pro hoc repositorio activatae sunt, simulatio etiam ad inscriptionem paginae proiecti operatur (ex `docs/` praebetur).

## Simulatio tridimensionalis

Unum documentum HTML sine ullis dependentiis retis: planeta, tres soles, Vacuum, rocheta Fenestrae, tabula pendulorum et lector novem voluminum (cum quaestione, indice, magnificatione textus et lectionis resumptione). Si navigatrum WebGL incipere non potest, lector operatur.

Ex fonte reficitur:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Apparatus mundi

[`seria/`](seria/) materias operis continet: [canonem](seria/canon.md) (numeros et regulas mundi), [atlantem](seria/atlas.md), [chronologiam et glossarium](seria/cronologie-glosar.md). Subdirectorium [`seria/aparat/`](seria/aparat/) notas auctoris servat, ex editione lectoris remotas. Eventus praedicunt.

## Editionem reficere (EPUB, PDF)

`pandoc` et Python 3 requiruntur; pro PDF etiam `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## De cooperatione cum intellegentia artificiali

Series una cum exemplari intellegentiae artificialis (Claude, Anthropic) conscripta est. Idea, mundus, structura, decreta canonis et ultima selectio auctoris sunt; textus pluribus vicibus una conceptus, recensitus et examinatus est (constantia numerorum, nominum et chronologiae per volumina). Simulatio tridimensionalis eodem modo constructa est.

## Licentia

- **Textus et codex** (liber, ductor, series, editiones, simulatio, scripta): [MIT](LICENSE). Libere uti, exscribere, mutare et iterum distribuere licet, nota iuris auctoris servata.
- **three.js** (in HTML inclusum): MIT, vide [NOTICE.md](NOTICE.md).

Pro editionibus impressis, sonoris, translationibus vel adaptationibus ad fines commerciales, auctori per profilum GitHub scribe.

## Historia / Index mutationum

Index mutationum integer in [`CHANGELOG.md`](CHANGELOG.md) invenitur. 2.2.0 (2026-10-27, praecedens: v2.1.0): nexus ad paginam praesentationis ex simulatione, cella sine rete pro ea, sex linguae README additae. 2.1.0 (2026-10-27, praecedens: v1.0.1): pagina praesentationis cum tegumento, summario et primo capite gratuito.

### 1.0.1 — 2026-10-22
- Pagina simulationis tridimensionalis (`docs/index.html`, etiam a GitHub Pages edita) nunc verum service worker et manifestum applicationis interretialis cum iconibus habet: installari potest et post primam visitationem sine rete aperitur. Documentum separatum `dist/pendulul-3d.html` munere immutatum est.
- Accessibilitas: unum tantum H1 et regio principalis; nullae violationes axe-core ad 360 px; omnis textus saltem 12 px; areae tactus maiores pro parvis botonibus, deslizatoribus et arca signandi.
- Content-Security-Policy stricta (scripta tantum per hash, sine rete) in paginam inserta est; pagina nihil ab alienis partibus oneratur (nullum CDN).

## Quomodo citetur

Vide [`CITATION.cff`](CITATION.cff).
