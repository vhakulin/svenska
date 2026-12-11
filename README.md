## License & Attribution

The compiled dataset in this repository is licensed under the **[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org)**. *(Note: Any build/sanitization scripts in this repository are separately licensed under the MIT License.)*

### Modifications Made
This dataset is a derived work created by:
1. Sanitizing and deduplicating headwords from the Swedish Kelly-list.
2. Enriching entries with translations sourced from Wiktionary and Argos Translate.
3. Merging primary frequency data from `wordfreq` with fallback frequencies from the Swedish Kelly-list, normalizing all values to the Zipf scale.

### Upstream Sources & Required Credits
* **Swedish Kelly-list (Lemmas, CEFR levels, fallback frequencies):**
  Derived from the [Swedish Kelly-list](https://sprakbanken.se/en/resources/kelly) by Språkbanken Text, licensed under CC BY-SA 3.0.
  *Citation:* Elena Volodina & Sofie Johansson Kokkinakis (2012). *Introducing Swedish Kelly-list, a new free e-resource for Swedish*. In LREC 2012 Proceedings, pp. 1040–1046. (Dataset DOI: `10.23695/6act-rs25`).
* **wordfreq (Primary frequencies):**
  Derived from [wordfreq](https://github.com/rspeer/wordfreq) by Robyn Speer, data licensed under CC BY-SA 4.0. Includes underlying frequency data derived from Google Books Ngram Viewer, OpenSubtitles, and SUBTLEX (which remains freely available data).
  *Citation:* Robyn Speer (2022). *rspeer/wordfreq: v3.0* (v3.0.2). Zenodo. `https://doi.org/10.5281/zenodo.7199437`.
* **Wiktionary (Primary translations):**
  Derived from [Wiktionary](https://www.wiktionary.org/) contributors, licensed under CC BY-SA 4.0.
* **Argos Translate (Fallback translations):**
  Generated using [Argos Translate](https://github.com), licensed under MIT / CC0.

