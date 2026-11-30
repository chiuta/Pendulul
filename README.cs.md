# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.1 · **Poslední aktualizace:** 22. listopadu 2026

**Stav:** stabilní · **Offline:** úplně (3D simulace a prezentační stránka neprovádějí žádné síťové požadavky; stažení vydání vyžaduje internet)

**Sci-fi román v devíti svazcích** od Alexia ve spolupráci s Claude (Anthropic).

Planeta kmitá mezi třemi hvězdami a černou dírou. Ve světě bez průmyslu má civilizace jen několik stále kratších oken, v nichž mohou rakety na střelný prach dosáhnout oběžné dráhy. Perioda každého kyvadla se zkracuje o čtyři roky a čtenář počítá spolu s postavami.

Jazyky rozhraní: **rumunština**.

## Prezentační stránka

[`docs/prezentare.html`](docs/prezentare.html) je jednosouborová prezentační stránka (v rumunštině): obálka, synopse, devět svazků a jejich formy, odkazy ke stažení vydání a bezplatná první kapitola (prolog a kapitoly 1–2 prvního svazku, beze změn). Neprovádí žádné síťové požadavky a neobsahuje JavaScript. Generuje se příkazem `python3 scripts/build_prezentare.py` z vlastních textů repozitáře a může sloužit jako vzor pro další knihy série (vyměňte obálku, synopsi a bezplatnou kapitolu). Pokud jsou zapnuté GitHub Pages, je dostupná na `/prezentare.html` vedle simulace. Od verze 2.2.0 na ni hostovaná simulace (`docs/index.html`) odkazuje z panelu „Vrstvy a možnosti“ („Pagina cărții“); samostatný soubor `dist/pendulul-3d.html` takový odkaz nemá (relativní odkaz by tam byl nefunkční) a stránka se pro offline použití ukládá do mezipaměti pomocí PWA.

## Jak číst

Svazky jsou určeny ke čtení **popořadě, od 1 do 9**. Každý má jinou formu.

| Sv. | Název | Forma |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | román, krátké kapitoly |
| 2 | [Patru voci](carte/02-patru-voci.md) | dvojité kapitoly, „nahoře“ a „dole“ |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | pět hlasů a atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | epistolární román ve 13 souborech |
| 5 | [Fanarele](carte/05-fanarele.md) | kronika vyprávěná z uzlů |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | jedna scéna z každého kyvadla |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | jediný vypravěč |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | dva neobvyklé hlasy |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | vyprávěný v obráceném pořadí |

[Průvodce čtenáře](ghid/ghidul-cititorului.md) má jednu část pro každý svazek, bez spoilerů. Čtěte jej jen do svazku, ke kterému jste dospěli; část „Po svazku 9“ obsahuje spoilery.

## Vydání

| Formát | Soubor |
| --- | --- |
| EPUB (s obálkou) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, formát A5, se záložkami | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3D simulace + čtečka, jediný soubor HTML, funguje offline | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Úplný text celé knihy, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Pokud jsou pro tento repozitář zapnuté GitHub Pages, simulace běží také na adrese stránky projektu (je poskytována z `docs/`).

## 3D simulace

Jediný soubor HTML bez síťových závislostí: planeta, tři slunce, Prázdnota, rakety Okna, mapa kyvadel a čtečka pro devět svazků (s vyhledáváním, obsahem, zvětšením textu a pokračováním ve čtení). Pokud prohlížeč nedokáže spustit WebGL, čtečka zůstává funkční.

Znovu se sestavuje ze zdrojů:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Aparát světa

V [`seria/`](seria/) jsou pracovní materiály: [kánon](seria/canon.md) (čísla a pravidla světa), [atlas](seria/atlas.md), [chronologie a slovník](seria/cronologie-glosar.md). Podadresář [`seria/aparat/`](seria/aparat/) uchovává autorovy poznámky, odstraněné z čtenářského vydání. Obsahují spoilery.

## Opětovné sestavení vydání (EPUB, PDF)

Vyžaduje `pandoc` a Python 3; pro PDF také `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## O spolupráci s umělou inteligencí

Série vznikla společně s modelem umělé inteligence (Claude, Anthropic). Myšlenka, svět, struktura, kánonická rozhodnutí a konečný výběr patří autorovi; text byl společně navržen, revidován a zkontrolován v několika kolech (soulad čísel, jmen a chronologie napříč svazky). 3D simulace vznikla stejným způsobem.

## Licence

- **Texty a kód** (kniha, průvodce, série, vydání, simulace, skripty): [MIT](LICENSE). Můžete je svobodně používat, kopírovat, upravovat a dále šířit při zachování oznámení o autorských právech.
- **three.js** (součást HTML): MIT, viz [NOTICE.md](NOTICE.md).

Pro tištěná vydání, audio, překlady nebo adaptace ke komerčním účelům napište autorovi prostřednictvím profilu na GitHubu.

## Historie / Seznam změn

Úplný seznam změn je v [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, předchozí: v2.1.0): odkaz na prezentační stránku ze simulace, offline mezipaměť pro ni, dalších šest jazyků README. 2.1.0 (2026-10-27, předchozí: v1.0.1): prezentační stránka s obálkou, synopsí a bezplatnou první kapitolou.

### 1.0.1 — 2026-10-22
- Stránka 3D simulace (`docs/index.html`, kterou publikuje také GitHub Pages) má nyní skutečný service worker a manifest webové aplikace s ikonami: lze ji nainstalovat a po první návštěvě se otevře offline. Samostatný soubor `dist/pendulul-3d.html` je funkčně beze změny.
- Přístupnost: právě jeden H1 a hlavní oblast (main landmark); žádná porušení axe-core při 360 px; veškerý text alespoň 12 px; větší dotykové plochy pro malá tlačítka, posuvníky a zaškrtávací políčko.
- Do stránky je zabudována přísná politika Content-Security-Policy (skripty pouze podle hashe, bez sítě); stránka nenačítá nic od třetích stran (žádné CDN).

## Jak citovat

Viz [`CITATION.cff`](CITATION.cff).
