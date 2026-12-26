# Дыялекталагічны атлас беларускай мовы / Dialectological Atlas of Belarusian

An interactive electronic version of the *Lexical Atlas of Belarusian Folk Dialects*
(ЛАБНГ, 5 volumes, 1993–1998, Institute of Linguistics, National Academy of Sciences
of Belarus). All 1,791 linguistic maps were digitized: 16,255 legend variants and
276,203 points in the project database, 267,619 of them shown on the maps.
Search by word or variant, hover a variant to highlight its points, browse the
catalogue of all 1,810 maps, or take the “Where are you from?” quiz based on
childhood words. The material reflects rural dialects of the second half of the
20th century. Original maps: https://philology.by/labng

`index.html` is a single self-contained static file (no backend, no external
requests except links to the original map PDFs); it works offline.

## Па-беларуску

Інтэрактыўная электронная версія «Лексічнага атласа беларускіх народных гаворак»
(ЛАБНГ, 5 тамоў, 1993–1998, Інстытут мовазнаўства НАН Беларусі) для звычайных
людзей: як казалі дома. Алічбаваны ўсе 1 791 лінгвістычныя карты — 16 255
варыянтаў з легенд і 276 203 кропкі ў базе, з іх 267 619 паказана на мапах.
Пошук па слове або варыянце (паспрабуйце «сракапад»), падсветка варыянта пры
навядзенні, каталог усіх 1 810 карт і квіз «Адкуль ты?» па словах з дзяцінства.

Арыгіналы карт: https://philology.by/labng — у кожнай карты на старонцы ёсць
спасылка на PDF арыгінала.

## Дадзеныя / Data

У каталогу `data/`:

- `catalog.csv` — усе 1 810 карт: `concept_id`, том, тэма тома, нумар карты,
  назва, тып карты, тэма, спасылка на PDF арыгінала, лік варыянтаў, лік кропак
  у базе (`points_total`) і паказаных на мапе (`points_shown_on_map`).
- `variants.csv` — 16 255 варыянтаў з легенд: `variant_id`, карта
  (`concept_id`, том, нумар, назва), варыянт з націскам, як у атласе
  (`variant_as_in_atlas`), норма без націску для пошуку (`variant_norm`),
  лік кропак у базе і паказаных на мапе.
- `points-1.csv`, `points-2.csv`, `points-3.csv` — усе 276 203 кропкі
  (адзін файл, разбіты на тры часткі з аднолькавым загалоўкам):
  `concept_id`, `variant_id` (пусты ў
  7 кропак пілотных карт, дзе варыянт — групавы радок легенды), `lon`, `lat`,
  `confidence` (`h`/`m`/`l` — high/medium/low упэўненасць алічбоўкі),
  `shown_on_map` (1/0).

Правіла паказу кропак: кропкі ўнутры контуру Беларусі паказваюцца ўсе
(267 546); упэўненыя (`h`/`m`) кропкі звонку, але не далей за ~10 км ад мяжы,
прыцягнуты да мяжы на мапе (73); астатнія 8 584 кропкі па-за контурам схаваны
(`shown_on_map = 0`), унутр яны не зрушваюцца. У файлах кропак каардынаты —
як у базе, без прыцягвання.

## Агаворкі / Caveats

- Матэрыял атласа — сельскія гаворкі другой паловы XX стагоддзя, а не
  сённяшняя мова гарадоў.
- Кропкі — назіранні з сеткі абследавання (~180–216 пунктаў на карту), а не
  вёскі; назвы населеных пунктаў да кропак пакуль не прывязаны, каардынаты
  прыблізныя (дакладнасць — некалькі кіламетраў).
- 552 варыянты з легенд пакуль без кропак (пераважна рэдкія); яшчэ 138 радкоў
  легенд — загалоўкі груп без уласных кропак.
- Гэты рэпазіторый — незалежная алічбоўка і візуалізацыя; арыгінальныя карты
  ЛАБНГ застаюцца першакрыніцай.
