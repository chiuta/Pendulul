# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.1 · **Palutni nevipe:** 22.11.2026

**Status:** stabilo · **Offline:** sa (e 3D simulacia thaj e pagina e prezentaciaki na kerena nijekh mangipe ando rjeti; te telines e editsie, trubul internet)

**Jek romanos science-fiction ando enja volumi** katar o Alexio, ande jekhetani buti le Claude-sa (Anthropic).

Jek planeta ankalel-peske maškar o trin ćhamni thaj jek kali gaura. Ande jek lumia bi industriako, e civilizacia si-la numaj nesave daja, sa maj cine, kana e rakete le puškaki-pudrako šaj ikljon ando orbito. E perioda vaćeskere pendulosli cinol pe štar berš, thaj o ćitime dinjol e personažonensa.

Čhibe le interfejsoski: **rumunikano**.

## Pagina e prezentaciaki

[`docs/prezentare.html`](docs/prezentare.html) si jek pagina e prezentaciaki ando jek file (ando rumunikani čhib): kopertina, sinopsisi, e enja volumi thaj lenge forme, linkurja vaš te telines e editsie thaj jek bi-lovengo angluno kapitolo (o prologo thaj o kapitoli 1–2 le volumosko 1, bi te ovel paruvdo). Na kerel nijekh mangipe ando rjeti thaj nane-la JavaScript. Kerdol katar `python3 scripts/build_prezentare.py` andar o ćaćo lil le repozitoriosko thaj šaj ovel misal vaš le avre lila e serijakere (parude e kopertina, e sinopsisi thaj o bi-lovengo kapitolo). Te si ankerdo GitHub Pages, del-pe ande `/prezentare.html` paš e simulacia. Katar 2.2.0, e simulacia anglini (`docs/index.html`) del linki ke late andar o panelo „Layers and options” („Pagina cărții”); o file korkoro `dist/pendulul-3d.html` nane-les kova linki (jek relativno linki ke leste ka ovel phagado), thaj e pagina garudol ando cache vaš offline phirdipe katar e PWA.

## Sar te ćitines les

E volumi trubun te ćitinen-pe **pe rig, katar 1 dži ki 9**. Sakoneste si aver forma.

| Vol. | Anav | Forma |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | roman, cine kapitoli |
| 2 | [Patru voci](carte/02-patru-voci.md) | dujenge kapitoli, „opre” thaj „tele” |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | panč glasurja thaj jek atlaso |
| 4 | [Arhivele](carte/04-arhivele.md) | roman ando lila, ande 13 file |
| 5 | [Fanarele](carte/05-fanarele.md) | hronika vaćardi katar e nodurja |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | jek scena katar sakone pendulo |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | jek korkoro vaćardo |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | duj glasurja ke na si sar sa |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | vaćardo pe pale rig |

O [Ghidi le ćititoreskoro](ghid/ghidul-cititorului.md) si-les jek kotor vaš sakone volumo, bi spoilerurja. Ćitin les numaj dži ko volumo kaj ala; o kotor „Pala volumo 9” si-les spoilerurja.

## Editsie

| Format | File |
| --- | --- |
| EPUB (kopertinasa) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, format A5, bookmarkurjenca | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3D simulacia + ćititori, jek file HTML, kerel buti offline | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Sa o lil le sa le kartjako, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Te si ankerdo GitHub Pages vaš kava repozitorio, e simulacia kerel buti vi ko adreso e paginako le projektosko (del-pe andar `docs/`).

## E 3D simulacia

Jek file HTML bi rjetako trubujipe: e planeta, e trin ćhamni, o Void, e rakete le Phandlo, e harta le pendulengiri thaj jek ćititori vaš e enja volumi (kidipnasa, kotorengo registro, bareder lil thaj ćitipe dži kaj ačhilas). Te o browseri na šaj te sikavel WebGL, o ćititori ačhel funkcionalo.

Kerdol pale andar o sourco:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## O aparato le lumiako

Ando [`seria/`](seria/) si e buti-materialurja: o [kanono](seria/canon.md) (e numerurja thaj e kanunurja le lumiako), o [atlaso](seria/atlas.md), e [hronologia thaj o glosaro](seria/cronologie-glosar.md). O telutno direktorio [`seria/aparat/`](seria/aparat/) ikerel e ramomata le autoreskere, ankaldine andar i editsie le ćititoreski. Si-len spoilerurja.

## Te kerel pale i editsie (EPUB, PDF)

Trubul `pandoc` thaj Python 3; vaš PDF, vi `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## Vaš e jekhetani buti e artificialo inteligencasa

E seria ramolas-pe ande jekhetani buti jek modelosa artificialo inteligencako (Claude, Anthropic). O gindo, i lumia, i struktura, o kanono thaj o agorutno alosaripe si le autoreskere; o lil ramolas, pale ćerdilas thaj phenjardilas jekhetane, ande nesave rundurja (o ćaćipe le numerengo, le anavengo thaj le hronologiako maškar e volumi). E 3D simulacia kerdilas ap-o ćhipe.

## Licenca

- **Lilorja thaj kodo** (i kartja, o ghidi, i seria, e editsie, e simulacia, e skripturja): [MIT](LICENSE). Šaj les, kopiis, paruves thaj te bičhales pale, ikerdindoj o notiso le autorosko xakaj.
- **three.js** (ando HTML): MIT, dikh [NOTICE.md](NOTICE.md).

Vaš e editsie ćhapime, audio, e rromanipa vaj e adaptacie vaš komercialo ćaćipe, ramo le autoreske pe o profilo GitHub.

## Istoria / Changelog

O sa o changelog si ando [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, anglunes: v2.1.0): linki ka i pagina e prezentaciaki andar e simulacia, offline cache vaš late, šov maj but čhiba le README. 2.1.0 (2026-10-27, anglunes: v1.0.1): pagina e prezentaciaki kopertinasa, sinopsisosa thaj angluno bi-lovengo kapitolo.

### 1.0.1 — 2026-10-22
- E pagina le 3D simulaciaki (`docs/index.html`, so vi o GitHub Pages ikalel) si-la akana ćaći service worker thaj jek web app manifesto ikonenca: šaj te instalines la thaj phundravel-pe offline palal o angluno avipe. O file korkoro `dist/pendulul-3d.html` nane paruvdo ande leski buti.
- Accessibility: pherdo jek H1 thaj jek main landmark; nijekh phagipe axe-core ke 360 px; sa o lil minimum 12 px; maj bare thaj bare butonurja vaš e cine butonurja, e slideruja thaj o checkboxi.
- Jek zurales Content-Security-Policy (skriptiurja numaj hashesa, bi rjetako) si ankerdi ande pagina; i pagina na lel ništo katar e trito rig (nijekh CDN).

## Sar te citines

Dikh [`CITATION.cff`](CITATION.cff).
