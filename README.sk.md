# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.1 · **Posledná aktualizácia:** 22. novembra 2026

**Stav:** stabilná · **Offline:** úplne (3D simulácia a prezentačná stránka nevykonávajú žiadne sieťové požiadavky; na stiahnutie vydaní je potrebný internet)

**Sci-fi román v deviatich zväzkoch** od Alexia v spolupráci s Claude (Anthropic).

Planéta kmitá medzi tromi hviezdami a čiernou dierou. Vo svete bez priemyslu má civilizácia iba niekoľko čoraz kratších okien, v ktorých môžu rakety na pušný prach dosiahnuť obežnú dráhu. Perióda každého kyvadla sa skracuje o štyri roky a čitateľ počíta spolu s postavami.

Jazyky rozhrania: **rumunčina**.

## Prezentačná stránka

[`docs/prezentare.html`](docs/prezentare.html) je jednosúborová prezentačná stránka (v rumunčine): obálka, synopsa, deväť zväzkov a ich formy, odkazy na stiahnutie vydaní a bezplatná prvá kapitola (prológ a kapitoly 1 – 2 prvého zväzku, nezmenené). Nevykonáva žiadne sieťové požiadavky a neobsahuje JavaScript. Generuje sa príkazom `python3 scripts/build_prezentare.py` z vlastných textov repozitára a môže slúžiť ako vzor pre ďalšie knihy série (nahraďte obálku, synopsu a bezplatnú kapitolu). Ak sú zapnuté GitHub Pages, sprístupňuje sa na `/prezentare.html` vedľa simulácie. Od verzie 2.2.0 na ňu hostovaná simulácia (`docs/index.html`) odkazuje z panela „Vrstvy a možnosti“ („Pagina cărții“); samostatný súbor `dist/pendulul-3d.html` takýto odkaz nemá (relatívny odkaz by tam bol nefunkčný) a stránka sa pre offline použitie ukladá do medzipamäte pomocou PWA.

## Ako čítať

Zväzky sa majú čítať **v poradí, od 1 do 9**. Každý má inú formu.

| Zv. | Názov | Forma |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | román, krátke kapitoly |
| 2 | [Patru voci](carte/02-patru-voci.md) | dvojité kapitoly, „hore“ a „dole“ |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | päť hlasov a atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | epistolárny román v 13 súboroch |
| 5 | [Fanarele](carte/05-fanarele.md) | kronika rozprávaná z uzlov |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | jedna scéna z každého kyvadla |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | jediný rozprávač |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | dva nezvyčajné hlasy |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | rozprávaný v opačnom poradí |

[Sprievodca čitateľa](ghid/ghidul-cititorului.md) má jednu časť pre každý zväzok, bez spoilerov. Čítajte ho len po zväzok, ku ktorému ste sa dostali; časť „Po zväzku 9“ obsahuje spoilery.

## Vydania

| Formát | Súbor |
| --- | --- |
| EPUB (s obálkou) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, formát A5, so záložkami | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3D simulácia + čítačka, jeden súbor HTML, funguje offline | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Úplný text celej knihy, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Ak sú pre tento repozitár zapnuté GitHub Pages, simulácia beží aj na adrese stránky projektu (sprístupňuje sa z `docs/`).

## 3D simulácia

Jeden súbor HTML bez sieťových závislostí: planéta, tri slnká, Prázdnota, rakety Okna, mapa kyvadiel a čítačka pre deväť zväzkov (s vyhľadávaním, obsahom, zväčšením textu a pokračovaním v čítaní). Ak prehliadač nedokáže spustiť WebGL, čítačka zostáva funkčná.

Znovu sa zostavuje zo zdrojov:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Aparát sveta

V [`seria/`](seria/) sú pracovné materiály: [kánon](seria/canon.md) (čísla a pravidlá sveta), [atlas](seria/atlas.md), [chronológia a slovník](seria/cronologie-glosar.md). Podadresár [`seria/aparat/`](seria/aparat/) uchováva autorove poznámky, odstránené z čitateľského vydania. Obsahujú spoilery.

## Opätovné zostavenie vydania (EPUB, PDF)

Vyžaduje `pandoc` a Python 3; pre PDF aj `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## O spolupráci s umelou inteligenciou

Séria vznikla spoločne s modelom umelej inteligencie (Claude, Anthropic). Myšlienka, svet, štruktúra, kánonické rozhodnutia a konečný výber patria autorovi; text bol spoločne navrhnutý, revidovaný a skontrolovaný v niekoľkých kolách (súlad čísel, mien a chronológie medzi zväzkami). 3D simulácia vznikla rovnakým spôsobom.

## Licencia

- **Texty a kód** (kniha, sprievodca, séria, vydania, simulácia, skripty): [MIT](LICENSE). Môžete ich voľne používať, kopírovať, upravovať a ďalej šíriť pri zachovaní oznámenia o autorských právach.
- **three.js** (súčasť HTML): MIT, pozri [NOTICE.md](NOTICE.md).

Pre tlačené vydania, audio, preklady alebo adaptácie na komerčné účely napíšte autorovi cez profil na GitHube.

## História / Zoznam zmien

Úplný zoznam zmien je v [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, predchádzajúca: v2.1.0): odkaz na prezentačnú stránku zo simulácie, offline medzipamäť pre ňu, ďalších šesť jazykov README. 2.1.0 (2026-10-27, predchádzajúca: v1.0.1): prezentačná stránka s obálkou, synopsou a bezplatnou prvou kapitolou.

### 1.0.1 — 2026-10-22
- Stránka 3D simulácie (`docs/index.html`, ktorú publikuje aj GitHub Pages) má teraz skutočný service worker a manifest webovej aplikácie s ikonami: dá sa nainštalovať a po prvej návšteve sa otvorí offline. Samostatný súbor `dist/pendulul-3d.html` je funkčne nezmenený.
- Prístupnosť: presne jeden H1 a hlavná oblasť (main landmark); žiadne porušenia axe-core pri 360 px; všetok text má aspoň 12 px; väčšie dotykové plochy pre malé tlačidlá, posuvníky a začiarkavacie políčko.
- Do stránky je zabudovaná prísna politika Content-Security-Policy (skripty iba podľa hashu, bez siete); stránka nenačítava nič od tretích strán (žiadne CDN).

## Ako citovať

Pozri [`CITATION.cff`](CITATION.cff).
