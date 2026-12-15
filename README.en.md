# Chinese tea and Yixing teapots

[Русский](README.md) · [Browse the table](teas.csv) · [Map](regions.geojson) · [Citation](CITATION.cff)

[Golden Monkey Tea](https://goldenmonkeytea.ru/) connects Chinese characters and Russian tea names to the lots behind them. Use the records to match labels, compare brewing ratios or identify teapot shapes. Flavour notes refer to individual lots. The same tea name can cover very different harvests.

**Version 1.0.0 · 15 December 2026**

| Resource | Coverage |
| --- | --- |
| [Tea table](teas.csv) · [JSON](teas.json) | 53 teas across 9 regions, with catalogue titles, normalized names and tasting or processing notes in Russian |
| [Brewing](brewing.json) | 46 starting ratios for 45 teas, with water volume, leaf weight, temperature and time where specified |
| [Glossary](dictionary.json) | 100 entries including the 53 tea names, with Chinese characters, tonal pinyin, Russian and English labels |
| [Yixing teapots](yixing-teapots.json) | 18 forms with identifying features in English and Russian |
| [Map](regions.geojson) | 10 city or county reference points linked to tea records |

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) covers only six data files and five skill texts. [See the exact scope, exclusions and attribution example](DATA-LICENSE.md).

## Five AI skills for Chinese tea

Each folder contains a plain Markdown Agent Skill. Start with one question and compare the answer with the [source dataset](https://goldenmonkeytea.ru/open-data). Instructions are in Russian, with multilingual lookup and English examples below.

| Skill | Try asking |
| --- | --- |
| [Tea selection](skills/tea-selection/SKILL.md) | Which teas have honey notes with a nutty or floral aroma? |
| [Brewing](skills/tea-brewing/SKILL.md) | Compare both Feng Huang Dan Cong recipes for a 120 ml gaiwan. |
| [Tea names](skills/tea-names/SKILL.md) | Does 雀舌 identify a specific tea? |
| [Origins](skills/tea-origins/SKILL.md) | Which teas share the Hangzhou map point? |
| [Yixing shapes](skills/yixing-shapes/SKILL.md) | How can I tell Long Dan from Wen Dan in a photo? |

For Codex, copy the chosen folder to `~/.agents/skills/` and start a new session. Try `$tea-brewing` followed by your question. For offline use, place the data files linked in the skill beside its SKILL.md. The skills contain no executable scripts.

## One tea, two brewing methods

For [Phoenix Dan Cong](https://goldenmonkeytea.ru/product/fen-huan-dan-cun), the standard ratio is 7 g in 150 ml at 85 °C. The Chaozhou method uses 6–7 g in 100 ml at 90–95 °C with 2–7 second infusions. Keep each temperature with its corresponding ratio.

For a 120 ml gaiwan, scaling the first ratio gives **5.6 g** (7 × 120 / 150). The Chaozhou range becomes **7.2–8.4 g**. Scale the leaf weight only.

## Look up a name

Search for 雀舌 in the [table](teas.csv). Mengding Que She is a green tea from Sichuan. Wuyi Que She is an oolong from Fujian. The characters 蒙顶 and 武夷 distinguish the two origins. The ID in each row links to the brewing records.

Chinese 红茶 corresponds to *black tea* in English and *красный чай* in Russian. We use *dark tea* for 黑茶 and separate raw and ripe pu-erh for lookup.

## Distinguish teapot shapes

[Shi Piao](https://goldenmonkeytea.ru/live/mansheng-18-forms-part-8) has three feet and widens towards the base. [Long Dan and Wen Dan](https://goldenmonkeytea.ru/live/yixing-teapot-long-dan) differ in height and neck width. The selection includes 15 forms from the Chen Mansheng series and three from separate articles. Shape alone cannot establish authorship or date.

## Sources and citation

Each record links to its source. [Methods and field guide](METHODS.md) covers normalization, units, missing values and the limits of the map. Coordinates represent towns or counties, never individual tea gardens.

Please credit Golden Monkey Tea (Золотая Обезьяна), the dataset title, version and relevant source. See the [changelog](CHANGELOG.md). To suggest a correction, open an issue with the entry, proposed change and supporting reference.
