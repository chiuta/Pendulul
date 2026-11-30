# Pendulul

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.1 · **Son güncelleme:** 22.11.2026

**Durum:** kararlı · **Çevrimdışı:** tam (3B simülasyon ve tanıtım sayfası hiçbir ağ isteği yapmaz; baskıları indirmek için internet gerekir)

Alexio'nun Claude (Anthropic) ile iş birliği içinde yazdığı **dokuz ciltlik bir bilimkurgu romanı**.

Bir gezegen üç yıldız ile bir kara delik arasında salınır. Sanayisiz bir dünyada medeniyetin, barut roketlerinin yörüngeye ulaşabildiği yalnızca birkaç, giderek kısalan penceresi vardır. Her sarkacın periyodu dört yıl kısalır ve okur karakterlerle birlikte sayar.

Arayüz dilleri: **Rumence**.

## Tanıtım sayfası

[`docs/prezentare.html`](docs/prezentare.html), (Rumence) tek dosyalık bir tanıtım sayfasıdır: kapak, özet, dokuz cilt ve biçimleri, baskıların indirme bağlantıları ve ücretsiz bir ilk bölüm (1. cildin prologu ile 1–2. bölümleri, değiştirilmeden). Hiçbir ağ isteği yapmaz ve JavaScript içermez. Deponun kendi metninden `python3 scripts/build_prezentare.py` ile üretilir ve serinin diğer kitapları için model olabilir (kapağı, özeti ve ücretsiz bölümü değiştirin). GitHub Pages etkinse, simülasyonun yanında `/prezentare.html` adresinde sunulur. 2.2.0'dan beri barındırılan simülasyon (`docs/index.html`), "Layers and options" panelinden ("Pagina cărții") buna bağlantı verir; bağımsız `dist/pendulul-3d.html` dosyasında böyle bir bağlantı yoktur (göreli bir bağlantı orada bozuk olurdu) ve sayfa PWA tarafından çevrimdışı kullanım için önbelleğe alınır.

## Nasıl okunur

Ciltlerin **sırayla, 1'den 9'a** okunması amaçlanmıştır. Her birinin farklı bir biçimi vardır.

| Cilt | Başlık | Biçim |
| --- | --- | --- |
| 1 | [Arhivista](carte/01-arhivista.md) | roman, kısa bölümler |
| 2 | [Patru voci](carte/02-patru-voci.md) | çift bölümler, "yukarıda" ve "aşağıda" |
| 3 | [Cinci faze](carte/03-cinci-faze.md) | beş ses ve bir atlas |
| 4 | [Arhivele](carte/04-arhivele.md) | mektup biçiminde roman, 13 dosyada |
| 5 | [Fanarele](carte/05-fanarele.md) | düğümlerden anlatılan vakayiname |
| 6 | [Cele douăzeci de pendule](carte/06-cele-douazeci-de-pendule.md) | her sarkaçtan bir sahne |
| 7 | [Cel din toate pendulele](carte/07-cel-din-toate-pendulele.md) | tek bir anlatıcı |
| 8 | [Cei care nu vorbesc](carte/08-cei-care-nu-vorbesc.md) | iki alışılmadık ses |
| 9 | [Cel care ajustează orbita](carte/09-cel-care-ajusteaza-orbita.md) | tersten anlatılan |

[Okur Rehberi](ghid/ghidul-cititorului.md)'nde her cilt için, spoiler içermeyen bir bölüm vardır. Yalnızca ulaştığınız cilde kadar okuyun; "9. ciltten sonra" bölümü spoiler içerir.

## Baskılar

| Biçim | Dosya |
| --- | --- |
| EPUB (kapaklı) | [`dist/Pendulul.epub`](dist/Pendulul.epub) |
| PDF, A5 boyut, yer imleriyle | [`dist/Pendulul.pdf`](dist/Pendulul.pdf) |
| 3B simülasyon + okuyucu, tek HTML dosyası, çevrimdışı çalışır | [`dist/pendulul-3d.html`](dist/pendulul-3d.html) |
| Tüm kitabın tam metni, Markdown | [`dist/Pendulul-ed-cititor.md`](dist/Pendulul-ed-cititor.md) |

Bu depo için GitHub Pages etkinse, simülasyon proje sayfası adresinde de çalışır (`docs/` dizininden sunulur).

## 3B simülasyon

Ağ bağımlılığı olmayan tek bir HTML dosyası: gezegen, üç güneş, Boşluk (the Void), Pencere roketleri, sarkaçların haritası ve dokuz cilt için bir okuyucu (arama, içindekiler, metin büyütme ve okumaya devam etme ile). Tarayıcı WebGL'i başlatamazsa okuyucu işlevsel kalır.

Kaynaktan yeniden derlenir:

```bash
cd simulare
npm install
npm run build        # scrie ../dist/pendulul-3d.html și ../docs/index.html
```

## Dünya aygıtı

[`seria/`](seria/) çalışma malzemelerini barındırır: [kanon](seria/canon.md) (dünyanın rakamları ve kuralları), [atlas](seria/atlas.md), [kronoloji ve sözlük](seria/cronologie-glosar.md). [`seria/aparat/`](seria/aparat/) alt dizini, okur baskısından çıkarılmış yazar notlarını tutar. Spoiler içerirler.

## Baskıyı yeniden derleme (EPUB, PDF)

`pandoc` ve Python 3 gerekir; PDF için ayrıca `playwright` (Chromium) gerekir.

```bash
python3 scripts/build_book.py          # EPUB + PDF în dist/
python3 scripts/build_book.py epub     # doar EPUB
```

## Yapay zekâ ile iş birliği hakkında

Seri, bir yapay zekâ modeliyle (Claude, Anthropic) birlikte yazıldı. Fikir, dünya, yapı, kanon kararları ve nihai seçim yazara aittir; metin, birkaç turda (ciltler arasında rakamların, adların ve kronolojinin tutarlılığı) birlikte taslak halinde yazıldı, gözden geçirildi ve denetlendi. 3B simülasyon da aynı şekilde yapıldı.

## Lisans

- **Metinler ve kod** (kitap, rehber, seri, baskılar, simülasyon, betikler): [MIT](LICENSE). Telif hakkı bildirimini koruyarak serbestçe kullanabilir, kopyalayabilir, değiştirebilir ve yeniden dağıtabilirsiniz.
- **three.js** (HTML'ye dâhil): MIT, bkz. [NOTICE.md](NOTICE.md).

Ticari amaçlı basılı baskılar, ses kayıtları, çeviriler veya uyarlamalar için GitHub profili üzerinden yazara yazın.

## Geçmiş / Değişiklik günlüğü

Tam değişiklik günlüğü [`CHANGELOG.md`](CHANGELOG.md) dosyasındadır. 2.2.0 (2026-10-27, önceki: v2.1.0): simülasyondan tanıtım sayfasına bağlantı, bunun için çevrimdışı önbellek, altı README dili daha. 2.1.0 (2026-10-27, önceki: v1.0.1): kapaklı, özetli ve ücretsiz ilk bölümlü tanıtım sayfası.

### 1.0.1 — 2026-10-22
- 3B simülasyon sayfası (`docs/index.html`, aynı zamanda GitHub Pages tarafından yayımlanır) artık gerçek bir service worker'a ve simgeli bir web uygulaması manifestosuna sahiptir: yüklenebilir ve ilk ziyaretten sonra çevrimdışı açılır. Bağımsız `dist/pendulul-3d.html` dosyası işlev olarak değişmemiştir.
- Erişilebilirlik: tam olarak bir H1 ve bir main landmark; 360 px'te axe-core ihlali yok; tüm metin en az 12 px; küçük düğmeler, kaydırıcılar ve onay kutusu için daha büyük dokunma hedefleri.
- Sıkı bir Content-Security-Policy (betikler yalnızca karma ile, ağ yok) sayfaya gömülüdür; sayfa üçüncü taraflardan hiçbir şey yüklemez (CDN yok).

## Nasıl atıf yapılır

Bkz. [`CITATION.cff`](CITATION.cff).
