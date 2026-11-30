# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.1 · **Zadnje ažuriranje:** 22. studenoga 2026.

**Status:** stabilna · **Izvan mreže:** potpuno (3D simulacija i prezentacijska stranica ne šalju mrežne zahtjeve; za preuzimanje izdanja potreban je internet)

**Znanstvenofantastični roman u devet svezaka** autora Alexia, u suradnji s Claudeom (Anthropic).

Planet se njiše između triju zvijezda i crne rupe. U svijetu bez industrije civilizacija ima tek nekoliko sve kraćih prozora u kojima rakete na barut mogu doseći orbitu. Period svakog njihala skraćuje se za četiri godine, a čitatelj broji zajedno s likovima.

Jezici sučelja: **rumunjski**.

## Prezentacijska stranica

[`docs/prezentare.html`](docs/prezentare.html) je prezentacijska stranica u jednoj datoteci (na rumunjskom): naslovnica, sinopsis, devet svezaka i njihovi oblici, poveznice za preuzimanje izdanja i besplatno prvo poglavlje (prolog i poglavlja 1–2 prvog sveska, nepromijenjeni). Ne šalje mrežne zahtjeve i nema JavaScript. Generira se naredbom `python3 scripts/build_prezentare.py` iz vlastitih tekstova repozitorija i može poslužiti kao uzor za ostale knjige serijala (zamijenite naslovnicu, sinopsis i besplatno poglavlje). Ako su GitHub Pages uključeni, poslužuje se na adresi `/prezentare.html` pored simulacije. Od verzije 2.2.0 hostirana simulacija (`docs/index.html`) povezuje se na nju iz ploče „Slojevi i opcije“ („Pagina cărții“); samostalna datoteka `dist/pendulul-3d.html` nema takvu poveznicu (relativna bi poveznica tamo bila neispravna), a stranica se sprema u predmemoriju za izvanmrežnu uporabu putem PWA-a.

## Kako čitati

Svesci su zamišljeni za čitanje **redom, od 1 do 9**. Svaki ima drukčiji oblik.

| Sv. | Naslov | Oblik |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | roman, kratka poglavlja |
| 2 | [Patru voci](carte/02-patru-voci.md) | dvostruka poglavlja, „gore“ i „dolje“ |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | pet glasova i atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | epistolarni roman u 13 datoteka |
| 5 | [Fanarele](carte/05-fanarele.md) | kronika ispričana iz čvorova |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | po jedna scena iz svakog njihala |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | jedan jedini pripovjedač |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | dva neobična glasa |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | ispričan obrnutim redoslijedom |

[Vodič za čitatelje](ghid/ghidul-cititorului.md) ima po jedan odjeljak za svaki svezak, bez spoilera. Čitajte ga samo do sveska do kojeg ste stigli; odjeljak „Nakon sveska 9“ sadrži spoilere.

## Izdanja

| Format | Datoteka |
| --- | --- |
| EPUB (s naslovnicom) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, format A5, sa zabilješkama | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3D simulacija + čitač, jedna HTML datoteka, radi izvan mreže | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Cjeloviti tekst cijele knjige, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Ako su GitHub Pages uključeni za ovaj repozitorij, simulacija radi i na adresi stranice projekta (poslužuje se iz `docs/`).

## 3D simulacija

Jedna HTML datoteka bez mrežnih ovisnosti: planet, tri sunca, Praznina, rakete Prozora, karta njihala i čitač za devet svezaka (s pretraživanjem, sadržajem, povećanjem teksta i nastavkom čitanja). Ako preglednik ne može pokrenuti WebGL, čitač ostaje funkcionalan.

Ponovno se gradi iz izvora:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Aparat svijeta

U [`seria/`](seria/) nalaze se radni materijali: [kanon](seria/canon.md) (brojke i pravila svijeta), [atlas](seria/atlas.md), [kronologija i pojmovnik](seria/cronologie-glosar.md). Podmapa [`seria/aparat/`](seria/aparat/) čuva autorove bilješke, uklonjene iz čitateljskog izdanja. Sadrže spoilere.

## Ponovna izgradnja izdanja (EPUB, PDF)

Zahtijeva `pandoc` i Python 3; za PDF također `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## O suradnji s umjetnom inteligencijom

Serijal je napisan zajedno s modelom umjetne inteligencije (Claude, Anthropic). Zamisao, svijet, struktura, kanonske odluke i konačni izbor pripadaju autoru; tekst je sastavljen, revidiran i provjeren zajedno, u nekoliko krugova (usklađenost brojki, imena i kronologije među svescima). 3D simulacija izgrađena je na isti način.

## Licencija

- **Tekstovi i kod** (knjiga, vodič, serijal, izdanja, simulacija, skripte): [MIT](LICENSE). Možete ih slobodno koristiti, kopirati, mijenjati i dalje distribuirati uz zadržavanje obavijesti o autorskim pravima.
- **three.js** (uključen u HTML): MIT, vidi [NOTICE.md](NOTICE.md).

Za tiskana izdanja, audio, prijevode ili prilagodbe u komercijalne svrhe pišite autoru putem GitHub profila.

## Povijest / Popis promjena

Cjeloviti popis promjena nalazi se u [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, prethodna: v2.1.0): poveznica na prezentacijsku stranicu iz simulacije, izvanmrežna predmemorija za nju, još šest jezika README-a. 2.1.0 (2026-10-27, prethodna: v1.0.1): prezentacijska stranica s naslovnicom, sinopsisom i besplatnim prvim poglavljem.

### 1.0.1 — 2026-10-22
- Stranica 3D simulacije (`docs/index.html`, koju objavljuje i GitHub Pages) sada ima pravi service worker i manifest web-aplikacije s ikonama: može se instalirati i otvara se izvan mreže nakon prvog posjeta. Samostalna datoteka `dist/pendulul-3d.html` funkcionalno je nepromijenjena.
- Pristupačnost: točno jedan H1 i glavno područje (main landmark); bez povreda axe-corea pri 360 px; sav tekst najmanje 12 px; veće površine za dodir za male gumbe, klizače i potvrdni okvir.
- U stranicu je ugrađena stroga politika Content-Security-Policy (skripte samo prema hashu, bez mreže); stranica ne učitava ništa od trećih strana (bez CDN-a).

## Kako citirati

Vidi [`CITATION.cff`](CITATION.cff).
