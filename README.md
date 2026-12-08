# Mexico government housing-offer registry (July 2026): sample and aggregates

100,804 housing offers of a government housing agency's registry in Mexico, collected July 11 to 12, 2026, with state, municipality (with its official INEGI code), neighborhood, postal code, price and the number of homes in each offer. This dataset is a free trailer of that table: a 450-row sample, offers and homes by state and municipality, and the data dictionary.

This is not an auction or repossession inventory: it is housing offered to members of a public housing fund, as it was on the collection dates.

**Full dataset:** 100,804 rows in 24 columns, one per offer; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-government-housing-offer-registry-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 450 offers drawn for this copy from a 500-row random selection of the file |
| `aggregates/offers_by_state.csv` | Offers and homes per state (with INEGI state keys), counted on the full file; no prices |
| `aggregates/offers_by_municipality.csv` | Offers and homes per municipality (with INEGI codes), counted on the full file: municipalities with 25 offers or more, the rest of each state together as «Other municipalities»; no prices |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the full file

- 100,804 offers covering 742,438 homes, collected July 11 to 12, 2026. One row is one offer: a housing front and a prototype, with one or several homes.
- 23 of the 32 states: there are no rows for Quintana Roo, San Luis Potosí, Sinaloa, Sonora, Tabasco, Tamaulipas, Tlaxcala, Veracruz or Zacatecas.
- Each row has the price of the offer, state, municipality, city, neighborhood, postal code, construction progress, number of homes and the collection timestamp; property type and surface only where the prototype's name says them.

## What Noctivel adds

- State names written as the 32 federal entities, with INEGI state and municipality codes.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags for prices, neighborhood names and repeated content; rows are flagged, not removed.
- Its own row identifier; no contact columns, no free text and none of the source's record, loan or case numbers.

## Provenance

Noctivel collected these data from July 11, 2026 to July 12, 2026 with its own software, automatically and without the source taking part, from the housing-offer search pages of a government housing agency. Getting them requires no account or login. There is no license or agreement with the source, and the source does not endorse this file. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Prices as offered, in pesos (the source prints no currency; pesos are assumed), not closing prices or appraisals. 87 rows have no price.
- It is what our software obtained, not checked to be the source's whole inventory. The missing states are those that follow Querétaro in alphabetical order (except Yucatán), consistent with a collection that stopped there; Querétaro may be missing offers, and Yucatán's 100 rows look like a test run.
- Property type is present on 1.4% of rows and surface on 2.2%; there are no coordinates, bedrooms or bathrooms.
- Neighborhoods, municipalities and postal codes were not checked for accuracy; 1,924 rows keep characters damaged at the source.
- 5,469 rows repeat the content of an earlier one (offers of different fronts can coincide); they are flagged, not removed.
- Do not add these rows to those of other sources.
- A fixed-date file: it is not updated and there are no later deliveries.
- The sample is small: use it to see the data, not to estimate prices or shares.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico government housing-offer registry: sample and aggregates. Version v2026.12.
