# Open food data

Food composition data in plain CSV: the same foods in nine official tables, household portion weights, raw to cooked factors, and packaged foods by country.

The files are the ones published at [daylory.com/open-data](https://daylory.com/open-data/).

## Licenses

There is no single license for this repository. Every file has one source and keeps that source's terms. The license is written on every row of the CSV and in a notice in [`licenses/`](licenses/).

## Files

| File | What it holds | Rows | License |
|---|---|---|---|
| [`data/foods-usda.csv`](data/foods-usda.csv) | Common foods, USDA | 85 | [CC0 1.0](licenses/foods-usda.txt) |
| [`data/foods-ciqual.csv`](data/foods-ciqual.csv) | Common foods, CIQUAL | 71 | [Licence Ouverte Etalab 2.0](licenses/foods-ciqual.txt) |
| [`data/portions-usda.csv`](data/portions-usda.csv) | Household portions, USDA | 60 | [CC0 1.0](licenses/portions-usda.txt) |
| [`data/cooking-factors-usda.csv`](data/cooking-factors-usda.csv) | Raw to cooked factors, USDA | 8 | [CC0 1.0](licenses/cooking-factors-usda.txt) |
| [`data/cooking-factors-ciqual.csv`](data/cooking-factors-ciqual.csv) | Raw to cooked factors, CIQUAL | 6 | [Licence Ouverte Etalab 2.0](licenses/cooking-factors-ciqual.txt) |
| [`data/official-tables/usda.csv`](data/official-tables/usda.csv) | Same foods in USDA, United States | 31 | [CC0 1.0](licenses/official-tables--usda.txt) |
| [`data/official-tables/ciqual.csv`](data/official-tables/ciqual.csv) | Same foods in CIQUAL, France | 31 | [Licence Ouverte Etalab 2.0](licenses/official-tables--ciqual.txt) |
| [`data/official-tables/bls.csv`](data/official-tables/bls.csv) | Same foods in BLS, Germany | 31 | [CC BY 4.0](licenses/official-tables--bls.txt) |
| [`data/official-tables/blv.csv`](data/official-tables/blv.csv) | Same foods in BLV, Switzerland | 31 | [Reuse allowed, also commercial, with attribution](licenses/official-tables--blv.txt) |
| [`data/official-tables/cofid.csv`](data/official-tables/cofid.csv) | Same foods in CoFID, United Kingdom | 31 | [Open Government Licence v3.0](licenses/official-tables--cofid.txt) |
| [`data/official-tables/sv.csv`](data/official-tables/sv.csv) | Same foods in Livsmedelsverket, Sweden | 29 | [CC BY 4.0](licenses/official-tables--sv.txt) |
| [`data/official-tables/mext.csv`](data/official-tables/mext.csv) | Same foods in MEXT, Japan | 31 | [MEXT terms of use: reuse allowed with attribution](licenses/official-tables--mext.txt) |
| [`data/official-tables/tfda.csv`](data/official-tables/tfda.csv) | Same foods in TFDA, Taiwan | 25 | [Open Government Data License, version 1.0 (Taiwan)](licenses/official-tables--tfda.txt) |
| [`data/official-tables/taco.csv`](data/official-tables/taco.csv) | Same foods in TACO, Brazil | 28 | [Reproduction allowed with attribution](licenses/official-tables--taco.txt) |
| [`data/nutrition-by-country.csv`](data/nutrition-by-country.csv) | Packaged foods by country | 115 | [ODbL 1.0](licenses/nutrition-by-country.txt) |
| [`data/piece-weights.csv`](data/piece-weights.csv) | Weight per piece from labels | 2 | [ODbL 1.0](licenses/piece-weights.txt) |

All values are per 100 g of edible portion unless the column says otherwise. An empty cell means the source gives no number, for example "traces" or "< 0.5". It never means zero.

## Same foods, nine tables

`data/official-tables/` matches 31 foods across 9 public tables, with the official code of each row.

- `equivalent` is `no` when the closest row describes a different food (roasted instead of raw, for example). `why_not` gives the reason.
- `carbs_include_fiber` tells you how the table counts carbohydrate. USDA, MEXT, TFDA and TACO include fiber. The European tables don't.
- `energy_kcal_same_formula` recalculates energy the same way for all tables: 4 kcal per gram of protein and of carbs without fiber, 9 of fat, 2 of fiber. CoFID carbs count 3.75 because they are expressed as monosaccharides. It's empty when fiber is missing.

What we found is explained in [Why official food tables disagree](https://daylory.com/en/why-food-tables-disagree/).

## Raw to cooked factors and portions

The factors are calculated from the calories or protein of the raw and cooked rows of the same table, so they depend on how much water that table's food absorbed. You can try them in the [raw to cooked converter](https://daylory.com/en/calculators/raw-to-cooked-weight/), which can also be [embedded on your site](https://daylory.com/en/embed/).

## Packaged foods by country

`data/nutrition-by-country.csv` and `data/piece-weights.csv` are medians of labels in Open Food Facts. They are under the ODbL, which asks you to share adapted databases under the same license.

## How to cite

Credit the source of each file you use:

- **USDA** (United States): U.S. Department of Agriculture, Agricultural Research Service. FoodData Central, SR Legacy (April 2018). fdc.nal.usda.gov
- **CIQUAL** (France): ANSES. Table de composition nutritionnelle des aliments Ciqual 2025, 19/11/2025. DOI 10.57745/RDMHWY
- **BLS** (Germany): Max Rubner-Institut (2025): Bundeslebensmittelschlüssel (BLS), Version 4.0 – Deutsche Nährstoffdatenbank. Karlsruhe. DOI: 10.25826/Data20251217-134202-0
- **BLV** (Switzerland): Schweizer Nährwertdatenbank V 7.1 (01.07.2026), Bundesamt für Lebensmittelsicherheit und Veterinärwesen BLV. naehrwertdaten.ch
- **CoFID** (United Kingdom): Contains public sector information licensed under the Open Government Licence v3.0. Public Health England, McCance and Widdowson’s Composition of Foods Integrated Dataset 2021.
- **Livsmedelsverket** (Sweden): Livsmedelsverket, Livsmedelsdatabasen (API, 2026). livsmedelsverket.se
- **MEXT** (Japan): Source: Ministry of Education, Culture, Sports, Science and Technology (MEXT), Standard Tables of Food Composition in Japan, 8th revised edition, 2023 supplement. Selection and layout by Daylory.
- **TFDA** (Taiwan): Taiwan Food and Drug Administration, Food Nutrient Database (data.gov.tw/dataset/8543). Provided under the Open Government Data License, version 1.0.
- **TACO** (Brazil): NEPA/UNICAMP. Tabela Brasileira de Composição de Alimentos (TACO), 4.ª edição revisada e ampliada. Campinas, 2011.
- **Open Food Facts**: Contains information from Open Food Facts, made available under the Open Database License (ODbL) 1.0. Derived values by Daylory.

To mention this compilation: Daylory, Open food data, 2026-12-29. https://daylory.com/open-data/

## Corrections

If a value differs from the original table, please open an issue with the file, the code and the official figure.

This is reference data, not medical or nutrition advice.
