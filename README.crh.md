# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.1 · **Soñki yañartma:** 22.11.2026

**Allı:** sabit · **Oflayn:** tam (3B simulâtsiya ve taqdimat saifesi ög ağğa hiç bir soraw yapmaylar; neşirlerni endirmek içün internet kerek)

Alexio'nıñ Claude (Anthropic) ile bir yerde yazğan **doquz ciltlik bir ilm-hayalıy romanı**.

Bir sayyare üç yıldız ve bir qara deşik arasında salınır. Sanayisiz bir dünyada medeniyetniñ, barut raketlerniñ yörüngege yetişe bilgen pek az, kederek qısqarğan pencereleri bar. Er salıncaqnıñ devri dört yıl qısqara, ve oquvcı qaharmanlar ile bir yerde sayır.

Interfeys tillerı: **romence**.

## Taqdimat saifesi

[`docs/prezentare.html`](docs/prezentare.html) — (romence) bir dosyalıq taqdimat saifesi: qapaq, hulâsa, doquz cilt ve olarnıñ şekilleri, neşirlerniñ endirme bağlantıları ve pulsuz bir ilk bölük (1-nci ciltniñ prologı ve 1–2-nci bapları, deñiştirilmegen). Ağğa hiç bir soraw yapmay ve JavaScript yoq. Depoñıñ öz metininden `python3 scripts/build_prezentare.py` ile yaratıla ve serianıñ diger kitapları içün ögrek ola bile (qapaqnı, hulâsanı ve pulsuz bölükni deñiştiriñiz). GitHub Pages açıq ise, simulâtsiyanıñ yanında `/prezentare.html` adresinde körsetile. 2.2.0'dan berli yerleştirilgen simulâtsiya (`docs/index.html`) oña "Layers and options" panelinden ("Pagina cărții") bağlana; ayrı `dist/pendulul-3d.html` dosyasında bu bağlantı yoq (nisbiy bağlantı orada buzuq olur edi) ve saife PWA vastasınen oflayn qullanuv içün keşte saqlana.

## Nasıl oqumaq kerek

Ciltler **sırasınen, 1-den 9-ğa qadar** oqulmaq kerek. Er birinde başqa şekil bar.

| Cilt | Serlevha | Şekil |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | roman, qısqa baplar |
| 2 | [Patru voci](carte/02-patru-voci.md) | çifte baplar, "yuqarıda" ve "aşağıda" |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | beş ses ve bir atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | mektüplerden ibaret roman, 13 dosyada |
| 5 | [Fanarele](carte/05-fanarele.md) | düğümlerden anlatılğan vaqayname |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | er salıncaqtan bir sahne |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | bir tek anlatıcı |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | eki adetsiz ses |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | tersine sıra ile anlatılğan |

[Oquvcı Rehberi](ghid/ghidul-cititorului.md)'nde er cilt içün, spoilersiz bir bölük bar. Onı faqat yetişkeniñiz ciltke qadar oquñız; "9-ncu ciltten soñ" bölügi spoiler ihtiva eter.

## Neşirler

| Şekil | Dosya |
| --- | --- |
| EPUB (qapaqlı) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, A5 ölçü, yer işaretleri ile | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3B simulâtsiya + oquvcı, bir HTML dosyası, oflayn çalışa | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Bütün kitapnıñ tam metni, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Bu depo içün GitHub Pages açıq ise, simulâtsiya proyekt saifesiniñ adresinde de çalışa (`docs/` içinden körsetile).

## 3B simulâtsiya

Ağğa bağlılığı olmağan bir tek HTML dosyası: sayyare, üç quyaş, Boşluq (the Void), Pencere raketleri, salıncaqlarnıñ haritası ve doquz cilt içün bir oquvcı (qıdıruv, mündericesi, metinni büyütüv ve oquvnı devam ettirüv ile). Brauzer WebGL'ni başlata bilmese, oquvcı işlevsel qala.

Menba kodundan yañıdan yığıla:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Dünya aparatı

[`seria/`](seria/) işçi materialnı saqlay: [kanon](seria/canon.md) (dünyanıñ sanları ve qaideleri), [atlas](seria/atlas.md), [xronologiya ve luğat](seria/cronologie-glosar.md). [`seria/aparat/`](seria/aparat/) alt cildi oquvcı neşirinden çıqarılğan müellif notalarını saqlay. Olarda spoiler bar.

## Neşirni yañıdan yığmaq (EPUB, PDF)

`pandoc` ve Python 3 kerek; PDF içün ayrıca `playwright` (Chromium) kerek.

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## Suniy aqıl ile bir yerde çalışuv aqqında

Seria suniy aqıl modeli (Claude, Anthropic) ile bir yerde yazıldı. Fikir, dünya, yapı, kanon qararları ve soñki saylav müellifke ait; metin birqaç turda (cilt arasında sanlarnıñ, adlarnıñ ve xronologiyanıñ tutarlılığı) bir yerde taslaq olaraq yazıldı, közden keçirildi ve teşkerildi. 3B simulâtsiya da bu şekilde yapıldı.

## Lisenziya

- **Metinler ve kod** (kitap, rehber, seria, neşirler, simulâtsiya, skriptler): [MIT](LICENSE). Müellif aqqı haberini saqlap, serbestçe qullana, kopiyalay, deñiştire ve yañıdan tarata bilesiñiz.
- **three.js** (HTML'ge kirsetilgen): MIT, bakıñız [NOTICE.md](NOTICE.md).

Ticariy maqsatlı basma neşirler, audio, tercimeler yaki uyğunlaştırmalar içün müellifke GitHub profili vastasınen yazıñız.

## Tarih / Deñişiklik jurnalı

Tam deñişiklik jurnalı [`CHANGELOG.md`](CHANGELOG.md) dosyasında. 2.2.0 (2026-10-27, evelki: v2.1.0): simulâtsiyadan taqdimat saifesine bağlantı, onıñ içün oflayn keş, altı README tili daa. 2.1.0 (2026-10-27, evelki: v1.0.1): qapaqlı, hulâsalı ve pulsuz ilk bölükli taqdimat saifesi.

### 1.0.1 — 2026-10-22
- 3B simulâtsiya saifesi (`docs/index.html`, GitHub Pages de yayımlay) endi aqiqiy service worker'ğa ve nışanlı bir web ilova manifestine saip: quruluşqa yaray ve ilk ziyaretten soñ oflayn açıla. Ayrı `dist/pendulul-3d.html` dosyası işlevi boyunca deñişmedi.
- Erişilebilirlik: tam bir H1 ve bir main landmark; 360 px'te axe-core bozuntısı yoq; bütün metin eñ az 12 px; kiçik tüymeler, sürgüçler ve işaretleme qutusı içün daa büyük tekkeşüv maqsatları.
- Qatı bir Content-Security-Policy (skriptler faqat hash ile, ağ yoq) saifege kirsetilgen; saife üçünci taraflardan hiç bir şey yüklemey (CDN yoq).

## Nasıl misal keltirmek kerek

Bakıñız [`CITATION.cff`](CITATION.cff).
