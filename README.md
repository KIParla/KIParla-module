# MODULE_NAME

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

> **Template setup — remove this note once done.** This template does not include
> `.github/workflows/notify-docs-site.yml`, since a module only needs it once it's
> actually been added to `docs-site/antora-playbook.yml`'s `content.sources` (dispatching
> a rebuild before that point is a no-op). Once your module is wired in there, copy
> `notify-docs-site.yml` from another module repo (e.g. `KIParla/ParlaBO`) into
> `.github/workflows/`, and add the `DOCS_SITE_TOKEN` secret to this repo
> (Settings → Secrets and variables → Actions) — see the copied file's header comment.

- [MODULE_NAME](#module_name)
	- [Repository organization](#repository-organization)
	- [Metadata](#metadata)
	- [Verticalized content](#verticalized-content)
	- [Data access](#data-access)
	- [How to cite](#how-to-cite)
	- [Changelog](#changelog)

MODULE_NAME is part of the larger [KIParla collection](https://www.kiparla.it),
which can be freely queried through the [NoSketch Engine interface](https://kiparla.it/search/).

MODULE_DESCRIPTION

## Repository organization

This repository contains:

* metadata for both speakers and conversations, in the [`metadata`](./metadata/) subfolder (see [metadata](#metadata) section below)
* descriptions of the set of transcription conventions used for this module ([Transcription conventions](./enriched-notation.md))

For each conversation you will find:

* `.eaf` file in [`eaf/`](./eaf/) folder: time-aligned enriched transcription, to be opened with [ELAN](https://archive.mpi.nl/tla/elan). For each speaker there are the tiers `ref@<speaker>` (the Transcription Units, time-aligned; the value is the `tu_id` of the `tsv/` file), `tx@<speaker>` (the enriched transcription of the unit: **the tier to edit**) and, in modules with translations, `ft@<speaker>` (free translation). The files are generated from the verticalized `tsv/` files, so they contain the normalized transcription (see [Verticalized content](#verticalized-content)); the audio is linked by relative path (`<code>.mp3`). After editing an `.eaf`, `sync.py --from-eaf` (in the [tools](https://github.com/KIParla/tools) repository) updates the `tsv/` file keeping `tu_id`, `token_id` and the annotations that exist only in the tsv (see [The ELAN file](https://github.com/KIParla/tools/blob/main/docs/modules/ROOT/pages/eaf-structure.adoc)).
* `.txt` file in [`linear-enriched/`](./linear-enriched/) folder: linearized enriched transcription.
* `.txt` file in [`linear-orthographic/`](./linear-orthographic/) folder: linearized transcription retaining only orthographic words.
* `.tsv` file in [`tsv/`](./tsv/) folder: verticalized version of the transcription, with enriched information decoupled from the text as features. See [Verticalized content](#verticalized-content) for more information.

Linear files in [`linear-enriched/`](./linear-enriched/) and [`linear-orthographic/`](./linear-orthographic/) contain one Transcription Unit (TU) per line. Each line has two columns: the first is the speaker code, and the second is the transcription. TUs are sorted by their start time.

## Metadata

Each participant and each conversation are associated to a series of metadata, that can be found in the
[`metadata/participants.tsv`](metadata/participants.tsv) and [`metadata/conversations.tsv`](metadata/conversations.tsv) files.
Metadata is to be interpreted as follows:

1. Participants metadata:
	- `code`: unique anonymized 5-char identifier for each participant. Unidentified or occasional participants are not given an individual code: they are transcribed with a placeholder made only of question marks, which has a row in this table with all other fields set to `N/A` (not available), the value used for any missing metadata. Within a conversation, placeholders are assigned in order of first appearance: `??` for the first unidentified speaker (and the only one, in most conversations), then `???`, `????`, and so on. The same placeholder in different conversations does not refer to the same person.
	- `gender`: either `M` for masculine or `F` for feminine
	- `age-range`: 5 years range including the participant's age.
	- `birth-region`: Italian region[^1] where the participant was born. If outside Italy, the label `estero` is used.
	- `occupation`: occupation of the participant, according to [ISTAT categories](https://professioni.istat.it/). For more information see [occupation label](./occupation-levels.md)
	- `study-level`: highest completed level of education[^3]
	- `L1`: participant's first language, can be either `italian`, `dialect` or `other`.
	- Additionally, the [`metadata/participants.tsv`](metadata/participants.tsv) also contains a `conversations` column that summarizes the conversations in which the participant appears.

2. Conversations metadata:
   - `code`: unique identifier for conversation
   - `type`: type of interaction
   - `duration`: duration of the conversation, expressed in `hh:mm:ss` format
   - `participants-number`: number of participants in the conversation
   - `languages`: languages spoken in the conversation, can be either `italian` or `dialect`, or both.
   - `year`: year of collection
   - `collection-point`: two-letter code of the collection area
   - `collection-region`: italian region where the collection point is located
   - `macro-region`: either `north`, `centre` or `south`
   - Additionally, the [`metadata/conversations.tsv`](metadata/conversations.tsv) also contains a `participants` field that recaps the codes of the participants to that conversation

[^1]: `abruzzo`, `basilicata`, `calabria`, `campania`, `emilia-romagna`, `friuli-venezia-giulia`, `lazio`, `liguria`, `lombardia`, `marche`, `molise`, `piemonte`, `puglia`, `sardegna`, `sicilia`, `toscana`, `trentino-alto-adige`, `umbria`, `valle-d-aosta`, `veneto`
[^3]: `primary-school`, `liceo-diploma`, `middle-school`, `phd`,  `technical-vocational-diploma`, `university-degree`, `university-degree-ongoing`, `foreign-diploma` (degree obtained abroad)

## Verticalized content

Conversations are also available in a vertical, pseudo-tokenized version in [`tsv/`](./tsv/).
Tokenization is obtained by validating the enriched transcription using custom [tools](https://github.com/LaboratorioSperimentale/kiparla-tools) and splitting on token boundaries: whitespaces, prosodic links (`=`), and apostrophes used for elision in Italian orthography. Each transcription-derived token is then documented on one row.

Each token is represented as 20 columns, as follows:

1. `token_id`: unique token identifier within the conversation (`<tu_id>-<token_index>`)
2. `speaker`: speaker `code` as it can be found in [`metadata/participants.tsv`](metadata/participants.tsv)
3. `tu_id`: progressive identifier assigned to transcription units
4. `id`: token index within the transcription unit (0-based)
5. `span`: portion of the original enriched transcription containing the token, including any variation marker that precedes it (`#`, `#*`, `$`, a unit-initial `# ` or `#_ `, or a `#_ ` later in the unit), so the original text can be rebuilt from this column
6. `form`: orthographic form of the token. This differs from the `span` as special symbols are stripped out and represented as `jefferson_feats`. Moreover, shortpauses (`(.)` in the transcription) are represented as `[PAUSE]` and unintelligible tokens (sequences of `x` in the transcription) are represented as `x`
7. `lemma`: reserved for a future lemmatization step; `_` for now
8. `upos`: reserved for a future POS-tagging step; `_` for now
9. `xpos`: reserved; `_` for now
10. `feats`: reserved; `_` for now
11. `deprel`: reserved for a future dependency-parsing step; `_` for now
12. `type`: one of
    - `linguistic`: everything that is considered to be a content linguistic token
    - `nonverbalbehavior`: used for transcribed non verbal behaviors, such as laughing or sighing
    - `shortpause`: identifies pauses
    - `unknown`: identifies unintelligible spans in transcription
    - `error`: residual class to mark cases where the transcription is not well formed according to enriched format. Therefore, the token is not analyzed and transcription will be corrected in future releases.
13. `meta_label`: reserved; `_` for now
14. `code-variation`: all variation features of the token (having to do with code switching and nonce formations), as pipe-separated `Key=Value` pairs (never empty, as the first one is always present):
    - `ContainsVariation`: unit-level flag, repeated on every token of the unit. `Yes` if any token of the unit has a `Code`, `No` otherwise
    - `Code`: token-level code change (other than standard Italian). Values:
      - `Other`: the token is in another language — a `#word`, or any token after a `#_` marker (which covers the rest of the transcription unit, or the whole unit when it is unit-initial)
      - `Unsure`: the code of the token can be assigned to more than one language (e.g. `#*word`, compatible with Italian and Spanish)
      - `Underspecified`: the token is in a unit that starts with `# `, which means that at least one word of that unit is assignable to a different language
    - `Language=<ISO code>`: present on tokens marked as belonging to a different language (or `NO_ISO_CODE` when the specific variety wasn't identified)
    - `Nonce=Yes`: nonce form that is not assignable to a given language, marked with `$` in the transcription
    Example: `ContainsVariation=Yes|Code=Other|Language=NO_ISO_CODE`
15. `jefferson_feats`: pipe-separated list of word-level features derived from the transcription in enriched format. More specifically:
    - `SpaceAfter=No`: no whitespace between this token and the next (e.g., `l'` in `l'anno`)
    - `ProsodicLink=Yes`: a prosodic link (`=`) to the following token
    - `Intonation` can assume values `Falling`, `Rising` or `WeaklyRising` and translates word final punctuation sign in enriched transcriptions (i.e., `.`, `?` and `,` respectively)
    - `Interrupted=Yes`: words interrupted in speech, transcribed with final `~` or `-`
    - `Truncated=Yes`: truncated forms (e.g., `anda'` for `andare`, common in some Italian varieties)
    - `Volume` can assume values `High` or `Low` and translates uppercase and `°` of the enriched transcription respectively
    - `Syllables=N`: number of syllables for `unknown` tokens (sequences of `x`)
16. `align`: alignment features for the first and last token of each TU, through `Begin=` and `End=` features expressed as seconds
17. `prolongations`: positions of sound prolongations (colons `:`) within the word, encoded as a comma-separated list of `<char_id>x<count>` pairs
	- `char_id` is the zero-based index of the character in the token's orthographic form
	- `count` is the number of consecutive colons immediately following that character in the original span
	- example: for span = `ese::mpio:`, its orthographic form is `esempio` and the prolongations field would assume value `2x2,6x1` (the 3rd letter `e` has 2 colons; the 7th letter `o` has 1 colon)
18. `pace`: marks whether the token participates in a fast or slow paced span within the word
	- Format: `Fast=<char_id_start>-<char_id_end>` or `Slow=<char_id_start>-<char_id_end>`
	- Indices are zero-based, inclusive, and refer to character positions in `form`
19. `guesses`: character span(s) transcribed as uncertain (i.e., in round brackets in the enriched transcription)
	- Format: `<char_id_start>-<char_id_end>(<guess_id>)` (zero-based, inclusive, over `form`)
20. `overlaps`: comma-separated list of character spans participating in simultaneous speech, with an overlap group identifier
	- Format: `<char_id_start>-<char_id_end>(<overlap_id>)`, where indices are zero-based, inclusive indices over `form` and `overlap_id` is the progressive number of the overlapping group within the TU
	- Examples: the span `e[se]mp[i` would be encoded as `1-3(2),5-6(3)` meaning that characters from position one (inclusive) to three (exclusive) participate to span number 2 while the last character (with id 5) participates to the third overlapping span of the transcription unit. When the overlapping id was not decidable, a `?` is used

## Data access

Due to GDPR restrictions, pseudo-anonymized audio files (MP3) are available under a restricted-access license. To request access, please contact the corpus coordinators through the KIParla website and follow the provided procedure.

## How to cite

To cite this module please include:

> CITATION

```bibtex
@BIBTEX_ENTRY
```

If you use the MODULE_NAME module in your research, please also reference this repository (commit/tag) in your data statement or appendix.

## Changelog

* YYYY-MM-DD vX.Y.Z
  * First release

-----

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
