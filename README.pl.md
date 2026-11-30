# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.1 · **Ostatnia aktualizacja:** 22 listopada 2026

**Status:** stabilna · **Offline:** w pełni (symulacja 3D i strona prezentacji nie wysyłają żadnych żądań sieciowych; pobranie wydań wymaga internetu)

**Powieść science fiction w dziewięciu tomach** autorstwa Alexia, we współpracy z Claude (Anthropic).

Planeta waha się między trzema gwiazdami a czarną dziurą. W świecie bez przemysłu cywilizacja ma tylko kilka coraz krótszych okien, w których rakiety na proch strzelniczy mogą dotrzeć na orbitę. Okres każdego wahadła skraca się o cztery lata, a czytelnik liczy razem z bohaterami.

Języki interfejsu: **rumuński**.

## Strona prezentacji

[`docs/prezentare.html`](docs/prezentare.html) to jednoplikowa strona prezentacji (po rumuńsku): okładka, streszczenie, dziewięć tomów i ich formy, linki do pobrania wydań oraz darmowy pierwszy rozdział (prolog i rozdziały 1–2 tomu 1, bez zmian). Nie wysyła żądań sieciowych i nie zawiera JavaScriptu. Jest generowana poleceniem `python3 scripts/build_prezentare.py` z własnych tekstów repozytorium i może służyć jako wzór dla pozostałych książek serii (należy wymienić okładkę, streszczenie i darmowy rozdział). Jeśli włączone są GitHub Pages, jest udostępniana pod adresem `/prezentare.html` obok symulacji. Od wersji 2.2.0 hostowana symulacja (`docs/index.html`) linkuje do niej z panelu „Warstwy i opcje” („Pagina cărții”); samodzielny plik `dist/pendulul-3d.html` nie ma takiego linku (względny link byłby tam zepsuty), a strona jest buforowana na potrzeby użycia offline przez PWA.

## Jak czytać

Tomy należy czytać **po kolei, od 1 do 9**. Każdy ma inną formę.

| Tom | Tytuł | Forma |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | powieść, krótkie rozdziały |
| 2 | [Patru voci](carte/02-patru-voci.md) | podwójne rozdziały, „na górze” i „na dole” |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | pięć głosów i atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | powieść epistolarna, w 13 plikach |
| 5 | [Fanarele](carte/05-fanarele.md) | kronika opowiedziana z węzłów |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | jedna scena z każdego wahadła |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | jeden narrator |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | dwa niezwykłe głosy |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | opowiedziany w odwrotnej kolejności |

[Przewodnik czytelnika](ghid/ghidul-cititorului.md) ma po jednej sekcji na każdy tom, bez spoilerów. Czytaj go tylko do tomu, do którego doszedłeś; sekcja „Po tomie 9” zawiera spoilery.

## Wydania

| Format | Plik |
| --- | --- |
| EPUB (z okładką) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, format A5, z zakładkami | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| Symulacja 3D + czytnik, jeden plik HTML, działa offline | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Pełny tekst całej książki, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Jeśli dla tego repozytorium włączone są GitHub Pages, symulacja działa również pod adresem strony projektu (jest serwowana z `docs/`).

## Symulacja 3D

Jeden plik HTML bez zależności sieciowych: planeta, trzy słońca, Pustka, rakiety Okna, mapa wahadeł i czytnik dziewięciu tomów (z wyszukiwaniem, spisem treści, powiększaniem tekstu i wznawianiem czytania). Jeśli przeglądarka nie może uruchomić WebGL, czytnik pozostaje sprawny.

Jest budowana ponownie ze źródeł:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Aparat świata

W [`seria/`](seria/) znajdują się materiały robocze: [kanon](seria/canon.md) (liczby i zasady świata), [atlas](seria/atlas.md), [chronologia i słowniczek](seria/cronologie-glosar.md). Podkatalog [`seria/aparat/`](seria/aparat/) przechowuje notatki autora, usunięte z wydania dla czytelnika. Zawierają spoilery.

## Ponowne budowanie wydania (EPUB, PDF)

Wymaga `pandoc` i Pythona 3; dla PDF także `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## O współpracy ze sztuczną inteligencją

Seria została napisana wspólnie z modelem sztucznej inteligencji (Claude, Anthropic). Pomysł, świat, struktura, decyzje kanoniczne i ostateczny wybór należą do autora; tekst był wspólnie pisany, poprawiany i sprawdzany w kilku rundach (spójność liczb, imion i chronologii między tomami). Symulacja 3D powstała w ten sam sposób.

## Licencja

- **Teksty i kod** (książka, przewodnik, seria, wydania, symulacja, skrypty): [MIT](LICENSE). Można je swobodnie używać, kopiować, modyfikować i dalej rozpowszechniać, zachowując informację o prawach autorskich.
- **three.js** (dołączony do HTML): MIT, zob. [NOTICE.md](NOTICE.md).

W sprawie wydań drukowanych, audio, tłumaczeń lub adaptacji do celów komercyjnych napisz do autora przez profil na GitHubie.

## Historia / Dziennik zmian

Pełny dziennik zmian znajduje się w [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, poprzednia: v2.1.0): link do strony prezentacji z symulacji, pamięć podręczna offline dla niej, kolejne sześć języków README. 2.1.0 (2026-10-27, poprzednia: v1.0.1): strona prezentacji z okładką, streszczeniem i darmowym pierwszym rozdziałem.

### 1.0.1 — 2026-10-22
- Strona symulacji 3D (`docs/index.html`, publikowana także przez GitHub Pages) ma teraz prawdziwy service worker i manifest aplikacji internetowej z ikonami: można ją zainstalować, a po pierwszej wizycie otwiera się offline. Samodzielny plik `dist/pendulul-3d.html` jest funkcjonalnie bez zmian.
- Dostępność: dokładnie jeden H1 i obszar główny (main landmark); brak naruszeń axe-core przy 360 px; cały tekst ma co najmniej 12 px; większe obszary dotykowe dla małych przycisków, suwaków i pola wyboru.
- W stronę wbudowano rygorystyczną politykę Content-Security-Policy (skrypty tylko po haszu, bez sieci); strona nie ładuje niczego od stron trzecich (bez CDN).

## Jak cytować

Zob. [`CITATION.cff`](CITATION.cff).
