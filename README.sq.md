# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.1 · **Përditësimi i fundit:** 22 nëntor 2026

**Gjendja:** e qëndrueshme · **Pa internet:** plotësisht (simulimi 3D dhe faqja e prezantimit nuk bëjnë asnjë kërkesë rrjeti; shkarkimi i botimeve kërkon internet)

**Një roman fantashkencor në nëntë vëllime** nga Alexio, në bashkëpunim me Claude (Anthropic).

Një planet lëkundet midis tri yjeve dhe një vrime të zezë. Në një botë pa industri, qytetërimi ka vetëm pak dritare, gjithnjë e më të shkurtra, në të cilat raketat me barut mund të arrijnë orbitën. Periudha e çdo lavjerrësi shkurtohet me katër vjet, dhe lexuesi numëron bashkë me personazhet.

Gjuhët e ndërfaqes: **rumanisht**.

## Faqja e prezantimit

[`docs/prezentare.html`](docs/prezentare.html) është një faqe prezantimi me një skedar të vetëm (në rumanisht): kopertina, përmbledhja, nëntë vëllimet dhe format e tyre, lidhjet për shkarkimin e botimeve dhe një kapitull i parë falas (prologu dhe kapitujt 1–2 të vëllimit 1, të pandryshuar). Nuk bën kërkesa rrjeti dhe nuk ka JavaScript. Gjenerohet me `python3 scripts/build_prezentare.py` nga tekstet e vetë depozitës dhe mund të shërbejë si model për librat e tjerë të serisë (zëvendësoni kopertinën, përmbledhjen dhe kapitullin falas). Nëse GitHub Pages është i aktivizuar, ofrohet te `/prezentare.html` pranë simulimit. Që nga 2.2.0, simulimi i strehuar (`docs/index.html`) lidhet me të nga paneli „Shtresat dhe opsionet“ („Pagina cărții“); skedari i pavarur `dist/pendulul-3d.html` nuk ka një lidhje të tillë (një lidhje relative do të ishte e prishur aty), dhe faqja ruhet në memorien e fshehtë për përdorim pa internet nga PWA.

## Si të lexohet

Vëllimet janë menduar të lexohen **me radhë, nga 1 në 9**. Secili ka një formë të ndryshme.

| Vëll. | Titulli | Forma |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | roman, kapituj të shkurtër |
| 2 | [Patru voci](carte/02-patru-voci.md) | kapituj të dyfishtë, „sipër“ dhe „poshtë“ |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | pesë zëra dhe një atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | roman epistolar, në 13 skedarë |
| 5 | [Fanarele](carte/05-fanarele.md) | kronikë e rrëfyer nga nyjet |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | një skenë nga çdo lavjerrës |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | një rrëfyes i vetëm |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | dy zëra të pazakontë |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | e rrëfyer në rend të kundërt |

[Udhëzuesi i lexuesit](ghid/ghidul-cititorului.md) ka një seksion për çdo vëllim, pa zbulime të rrëfimit (spoilers). Lexojeni vetëm deri te vëllimi ku keni arritur; seksioni „Pas vëllimit 9“ përmban zbulime të rrëfimit.

## Botimet

| Formati | Skedari |
| --- | --- |
| EPUB (me kopertinë) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, format A5, me faqeshënues | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| Simulim 3D + lexues, një skedar i vetëm HTML, punon pa internet | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Teksti i plotë i gjithë librit, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Nëse GitHub Pages është i aktivizuar për këtë depozitë, simulimi funksionon edhe në adresën e faqes së projektit (ofrohet nga `docs/`).

## Simulimi 3D

Një skedar i vetëm HTML pa varësi rrjeti: planeti, tri diejt, Zbrazëtia, raketat e Dritares, harta e lavjerrësve dhe një lexues për nëntë vëllimet (me kërkim, tabelë përmbajtjeje, zmadhim të tekstit dhe rinisje të leximit). Nëse shfletuesi nuk mund ta nisë WebGL, lexuesi mbetet funksional.

Rindërtohet nga burimi:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Aparati i botës

[`seria/`](seria/) përmban materialet e punës: [kanonin](seria/canon.md) (shifrat dhe rregullat e botës), [atlasin](seria/atlas.md), [kronologjinë dhe fjalorthin](seria/cronologie-glosar.md). Nënkatalogu [`seria/aparat/`](seria/aparat/) ruan shënimet e autorit, të hequra nga botimi i lexuesit. Ato përmbajnë zbulime të rrëfimit.

## Rindërtimi i botimit (EPUB, PDF)

Kërkon `pandoc` dhe Python 3; për PDF, gjithashtu `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## Rreth bashkëpunimit me inteligjencën artificiale

Seria u shkrua bashkë me një model të inteligjencës artificiale (Claude, Anthropic). Ideja, bota, struktura, vendimet kanonike dhe përzgjedhja përfundimtare i përkasin autorit; teksti u hartua, u rishikua dhe u kontrollua së bashku, në disa raunde (qëndrueshmëria e shifrave, e emrave dhe e kronologjisë midis vëllimeve). Simulimi 3D u ndërtua në të njëjtën mënyrë.

## Licenca

- **Tekstet dhe kodi** (libri, udhëzuesi, seria, botimet, simulimi, skriptet): [MIT](LICENSE). Mund t'i përdorni, kopjoni, ndryshoni dhe rishpërndani lirisht, duke ruajtur njoftimin e të drejtës së autorit.
- **three.js** (i përfshirë në HTML): MIT, shihni [NOTICE.md](NOTICE.md).

Për botime të shtypura, audio, përkthime ose përshtatje për qëllime tregtare, i shkruani autorit përmes profilit në GitHub.

## Historiku / Regjistri i ndryshimeve

Regjistri i plotë i ndryshimeve gjendet te [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, e mëparshmja: v2.1.0): lidhje drejt faqes së prezantimit nga simulimi, memorie e fshehtë pa internet për të, edhe gjashtë gjuhë të tjera të README. 2.1.0 (2026-10-27, e mëparshmja: v1.0.1): faqe prezantimi me kopertinë, përmbledhje dhe kapitull të parë falas.

### 1.0.1 — 2026-10-22
- Faqja e simulimit 3D (`docs/index.html`, e publikuar edhe nga GitHub Pages) tani ka një service worker të vërtetë dhe një manifest aplikacioni ueb me ikona: mund të instalohet dhe hapet pa internet pas vizitës së parë. Skedari i pavarur `dist/pendulul-3d.html` është i pandryshuar në funksion.
- Qasshmëria: saktësisht një H1 dhe një zonë kryesore (main landmark); asnjë shkelje e axe-core në 360 px; i gjithë teksti të paktën 12 px; zona prekjeje më të mëdha për butonat e vegjël, rrëshqitësit dhe kutinë e zgjedhjes.
- Një politikë e rreptë Content-Security-Policy (skriptet vetëm me hash, pa rrjet) është ndërtuar brenda faqes; faqja nuk ngarkon asgjë nga palë të treta (pa CDN).

## Si të citohet

Shihni [`CITATION.cff`](CITATION.cff).
