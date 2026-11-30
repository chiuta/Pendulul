# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.1 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plene (la 3D-simulado kaj la prezenta paĝo ne faras retajn petojn; elŝuti la eldonojn postulas interreton)

**Sciencfikcia romano en naŭ volumoj** de Alexio, en kunlaboro kun Claude (Anthropic).

Planedo oscilas inter tri steloj kaj nigra truo. En mondo sen industrio, la civilizo havas nur kelkajn fenestrojn, ĉiam pli mallongajn, en kiuj pulvaj raketoj povas atingi orbiton. La periodo de ĉiu pendolo mallongiĝas je kvar jaroj, kaj la leganto kalkulas kune kun la roluloj.

Interfacaj lingvoj: **rumana**.

## Prezenta paĝo

[`docs/prezentare.html`](docs/prezentare.html) estas unudosiera prezenta paĝo (en la rumana): kovrilo, sinoptiko, la naŭ volumoj kaj iliaj formoj, elŝutaj ligiloj por la eldonoj kaj senpaga unua ĉapitro (la prologo kaj la ĉapitroj 1–2 de la volumo 1, senŝanĝaj). Ĝi ne faras retajn petojn kaj ne havas JavaScript. Ĝi estas generata per `python3 scripts/build_prezentare.py` el la propra teksto de la deponejo kaj povas servi kiel modelo por la aliaj libroj de la serio (anstataŭigu la kovrilon, la sinoptikon kaj la senpagan ĉapitron). Se GitHub Pages estas ŝaltita, ĝi estas servata ĉe `/prezentare.html` apud la simulado. Ekde 2.2.0 la gastigita simulado (`docs/index.html`) ligas al ĝi el la panelo “Tavoloj kaj opcioj” (“Pagina cărții”); la memstara dosiero `dist/pendulul-3d.html` ne havas tian ligilon (relativa ligilo tie estus rompita), kaj la paĝo estas konservita en la kaŝmemoro por senreta uzo de la PWA.

## Kiel legi ĝin

La volumoj estas legendaj **laŭorde, de 1 ĝis 9**. Ĉiu havas malsaman formon.

| Vol. | Titolo | Formo |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | romano, mallongaj ĉapitroj |
| 2 | [Patru voci](carte/02-patru-voci.md) | duoblaj ĉapitroj, “supre” kaj “malsupre” |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | kvin voĉoj kaj atlaso |
| 4 | [Arhivele](carte/04-arhivele.md) | epistola romano, en 13 dosieroj |
| 5 | [Fanarele](carte/05-fanarele.md) | kroniko rakontata el nodoj |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | unu sceno el ĉiu pendolo |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | ununura rakontanto |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | du nekutimaj voĉoj |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | rakontita en inversa ordo |

La [Gvidlibro de la leganto](ghid/ghidul-cititorului.md) havas unu sekcion por ĉiu volumo, sen malkaŝo de intrigo. Legu ĝin nur ĝis la volumo, kiun vi atingis; la sekcio “Post la volumo 9” enhavas malkaŝojn de la intrigo.

## Eldonoj

| Formato | Dosiero |
| --- | --- |
| EPUB (kun kovrilo) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, formato A5, kun legosignoj | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3D-simulado + legilo, unu HTML-dosiero, funkcias senrete | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Plena teksto de la tuta libro, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Se GitHub Pages estas ŝaltita por ĉi tiu deponejo, la simulado funkcias ankaŭ ĉe la adreso de la projekta paĝo (ĝi estas servata el `docs/`).

## La 3D-simulado

Unu HTML-dosiero sen retaj dependecoj: la planedo, la tri sunoj, la Malpleno, la raketoj de la Fenestro, la mapo de la pendoloj kaj legilo por la naŭ volumoj (kun serĉo, enhavtabelo, tekstograndigo kaj reprenado de legado). Se la retumilo ne povas startigi WebGL, la legilo restas funkcia.

Ĝi estas rekonstruata el la fontkodo:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## La aparato de la mondo

[`seria/`](seria/) enhavas la laborajn materialojn: la [kanonon](seria/canon.md) (la nombroj kaj reguloj de la mondo), la [atlason](seria/atlas.md), la [kronologion kaj glosaron](seria/cronologie-glosar.md). La subdosierujo [`seria/aparat/`](seria/aparat/) konservas la notojn de la aŭtoro, forigitajn el la eldono de la leganto. Ili enhavas malkaŝojn de la intrigo.

## Rekonstruo de la eldono (EPUB, PDF)

Postulas `pandoc` kaj Python 3; por PDF, ankaŭ `playwright` (Chromium).

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## Pri la kunlaboro kun artefarita inteligento

La serio estis verkita kune kun modelo de artefarita inteligento (Claude, Anthropic). La ideo, la mondo, la strukturo, la kanonaj decidoj kaj la fina elekto apartenas al la aŭtoro; la teksto estis redaktita, reviziita kaj kontrolita kune, dum pluraj rondoj (konsekvenco de nombroj, nomoj kaj kronologio tra la volumoj). La 3D-simulado estis konstruita same.

## Licenco

- **Tekstoj kaj kodo** (libro, gvidlibro, serio, eldonoj, simulado, skriptoj): [MIT](LICENSE). Vi rajtas libere uzi, kopii, modifi kaj redistribui, konservante la avizon pri kopirajto.
- **three.js** (inkluzivita en la HTML): MIT, vidu [NOTICE.md](NOTICE.md).

Por presitaj eldonoj, aŭdlibroj, tradukoj aŭ adaptoj por komercaj celoj, skribu al la aŭtoro per la GitHub-profilo.

## Historio / Ŝanĝoprotokolo

La plena ŝanĝoprotokolo troviĝas en [`CHANGELOG.md`](CHANGELOG.md). 2.2.0 (2026-10-27, antaŭa: v2.1.0): ligilo al la prezenta paĝo el la simulado, senreta kaŝmemoro por ĝi, ses pliaj README-lingvoj. 2.1.0 (2026-10-27, antaŭa: v1.0.1): prezenta paĝo kun kovrilo, sinoptiko kaj senpaga unua ĉapitro.

### 1.0.1 — 2026-10-22
- La paĝo de la 3D-simulado (`docs/index.html`, ankaŭ publikigita de GitHub Pages) nun havas veran service worker kaj retaplikaĵan manifeston kun bildsimboloj: ĝi estas instalebla kaj malfermiĝas senrete post la unua vizito. La memstara dosiero `dist/pendulul-3d.html` estas senŝanĝa laŭfunkcie.
- Alirebleco: ĝuste unu H1 kaj ĉefa orientilo; neniuj malobservoj de axe-core ĉe 360 px; ĉiu teksto almenaŭ 12 px; pli grandaj tuŝceloj por la malgrandaj butonoj, glitiloj kaj la markobutono.
- Strikta Content-Security-Policy (skriptoj nur per haketo, neniu reto) estas konstruita en la paĝon; la paĝo ŝargas nenion de triaj partioj (neniu CDN).

## Kiel citi

Vidu [`CITATION.cff`](CITATION.cff).
