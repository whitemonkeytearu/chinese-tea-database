# Методика и поля · Methods and fields

## Отбор · Selection

На 15 декабря 2026 года отобраны 53 позиции с публичными карточками, указанием региона и описанием конкретного чая. Выборка показывает различия в названиях, происхождении и приготовлении. Один пример из Сычуани не означает, что весь Би Ло Чунь выращивают в этой провинции. Дегустационные признаки субъективны. Для сравнения используйте партию из поля `lot_ru`.

This is a curated sample of 53 individual listings as of 15 December 2026. A region identifies the selected example. It does not delimit every place that produces a tea of that name. Taste descriptions reflect the source listing. No independent tasting or laboratory analysis is implied.

## Структура · Field guide

UTF-8. В CSV и JSON совпадают все строки и поля чая. CSV uses a comma delimiter and a header. JSON tables are arrays of records.

| Поле · Field | Значение | Meaning |
| --- | --- | --- |
| `id` | Постоянный ключ записи чая | Tea record key |
| `name_ru`, `name_zh`, `pinyin`, `name_en` | Поисковые названия, упрощённые иероглифы, произношение и английское название или транскрипция | Search labels, simplified Chinese, tonal pinyin and English name or romanization |
| `type` | Группа чая для поиска | Lookup category, including separate raw and ripe pu-erh |
| `region` | Провинция или автономный район | Province or autonomous region |
| `lot_ru`, `note_ru` | Заголовок карточки и краткая характеристика | Catalogue title and a short note in Russian |
| `source` | Карточка или статья о предмете записи | Supporting page for the subject of the entry |
| `kind` | Группа словарного термина | Glossary grouping |
| `tea_id`, `tea_ids` | Ссылка на один или несколько ключей чая | One or more references to tea IDs |
| `romanized`, `shape_ru`, `shape_en` | Латинская запись названия формы без тонов и её признаки | Form name in Latin script without tones and distinguishing traits |

Словарь включает названия чаёв из основной таблицы. Написания для поиска, переводы и пиньинь подготовлены для этой выборки. В отдельных записях к имени добавлен регион, например 武夷 для улунов Уи. Сведения о чае и написание названия могут иметь разные источники. Написания 白牡丹, 凤凰单丛 и 祁门红茶 дополнительно сверены по [Heritage Museum of Asian Art](https://www.heritageasianart.org/chinesetea).

The glossary includes all the tea names in the table. Translations, spelling, spacing and pinyin have been normalized for lookup. A location prefix may distinguish similar names. The cited page supplies context and may use a different spelling. Match the glossary to a tea by `kind = tea` and `source`.

## Заваривание · Brewing

Для способа `standard` перенесены три числовых значения из блока заваривания карточки. В восьми карточках полного набора не было. Для Дань Цуна отдельно внесён вариант `chaozhou` из описания. Длительность одного пролива при отсутствии данных оставлена пустой (`null`).

For `standard`, water volume, leaf weight and temperature come from the listing's brewing panel. Eight teas lack a complete panel. The separate `chaozhou` row comes from the detailed instructions. Join `brewing.tea_id` to `teas.id`. A tea may have several methods.

| Поле · Field | Единицы · Units |
| --- | --- |
| `water_ml` | Объём воды · Water volume in millilitres |
| `leaf_g` | Масса сухого чая · Dry leaf in grams |
| `water_c` | Температура воды · Water temperature in degrees Celsius |
| `infusion_s` | Время одного пролива · Seconds per infusion |

Объём воды задан одним числом. Остальные измерения заданы парой [минимум, максимум]. Одинаковые границы означают одно рекомендованное значение. Время `null` означает, что длительность не указана.

Water volume is a scalar. Other measurements use inclusive [minimum, maximum] pairs. Equal endpoints denote a single recommendation. An unknown duration is null, never zero.

## География · Geography

Точки GeoJSON используют порядок `[долгота, широта]` в десятичных градусах. Поле `coordinate_source` ведёт к статье о местности. Поле `source` указывает пример чая, остальные ссылки доступны через `tea_ids`. Карта охватывает часть выборки.

GeoJSON coordinates use [longitude, latitude] in decimal degrees. Each reference point cites its geographical source in `coordinate_source`. The point represents a city or county associated with a selection of teas. Use `tea_ids` to look up all associated listings. The map only covers part of the table.
