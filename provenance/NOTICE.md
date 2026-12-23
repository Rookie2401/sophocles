# Sophocles: texts, rights and limits of this build

The reader's own page "Sources and limits", and "View sources" under each page, give every work's edition, transcription file, checksum, licence and changes. The full record is [data/SOURCES.json](../data/SOURCES.json); the licence text is [data/LICENSE.md](../data/LICENSE.md); the corrected readings are listed in [CORRECTIONS.md](CORRECTIONS.md).

## In short

- **Greek text of 7 works:** The Greek transcription is shared by the Perseus Digital Library (canonical-greekLit) under CC BY-SA 4.0; this reader’s text files are shared under the same licence. Changes: the transcription’s TEI XML was cut into the edition’s numbered lines for this reader, with the editor’s deletions, supplements and gaps shown as [ ], ⟨ ⟩ and ⟨…⟩. In this reader, 1 place, in Trachiniae: a reading of the transcription was corrected against the printed edition, where the transcription misread it. No word of the other works was changed. Each corrected place is marked in the text and listed under “View sources” with the transcription’s reading, the printed reading, the printed page and line and the scan, and in the correction log shipped with this reader (provenance/CORRECTIONS.md). These changes are not endorsed by the distributor.
- **Attribution:** Perseus Digital Library, Tufts University, https://www.perseus.tufts.edu/. Licence: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), https://creativecommons.org/licenses/by-sa/4.0/.
- **Greek text only:** the reader adds no translation, commentary or apparatus.
- **Word tables:** nothing of a dictionary is part of this site. When a word is tapped, the reader fetches the Greek word tables for the words of its line from the GoLearn Language Store on Hugging Face (https://huggingface.co/datasets/GoLearn/language-store), folder `lexicon/el/word`, at the fixed revision `fcc9dbee4a47b927de18384fe8efb74de7b4b012` (its manifest's SHA-256 `42a8df7c284d4e32f578cbbca753c2f8d16e2e370844cd46748eca12fda2191b`); files once fetched are kept in the browser. The reader is also set to the store revision `24b7b982479578277329eb103245a65c08ff2794` for any other request to the store: it is the revision these word tables were made from (their NOTICE.md: "Made from the store revision 24b7b982479578277329eb103245a65c08ff2794"); reading and tapping make no request to it, and none was made in any measured run. If the tables cannot be fetched, the word is not looked up and nothing is recorded.
- **Sources of the word tables** (the store's rights/el.md and lexicon/el/word/NOTICE.md at that revision): Wiktionary contributors, via kaikki.org, Ancient Greek tables (https://kaikki.org/dictionary/Ancient%20Greek/) and Modern Greek tables (https://kaikki.org/dictionary/Greek/: a small part of them, the Modern rows the reader uses when it reads these texts, is in the word files fetched at a tap, so a card can show a Modern Greek reading and then names these tables among its sources; the full Modern Greek tables of a word are fetched when its card's Variants panel or Go deeper is opened, or when reading a word needs a Modern row that the small part leaves out), CC BY-SA 4.0; MorphGNT (James K. Tauber and contributors, https://github.com/morphgnt/sblgnt), morphology CC BY-SA 3.0, over the SBL Greek New Testament (Society of Biblical Literature and Logos Bible Software), text CC BY 4.0; glosses from the Dodson, Abbott-Smith and Strong's lexicons, public domain. The reader works out its set of common words at each tap from the fetched MorphGNT rows; nothing lexical is compiled into the site. Share-alike: the tables are those sources' rows regrouped by written form, and each row stays under its source's licence.
- **“Instances in literature” on the word card:** counts and places from the GoLexicon index, in the same store, folder `lexicon/el/occurrences`, at the fixed revision `97d6c625f1813480a838b44014da71e8fb9ee9e3` (its manifest’s SHA-256 `d57185b67adb2b1c523ae43b818625d76b6e6a282140f27d98bb3b99e51fe7b9`), CC BY-SA 4.0. Nothing of it is part of this site. It is fetched only when that section of a card is opened: the manifest and a file of counts (a second one when a word is counted under another spelling), then a file of places when a text’s row is opened. It holds no running text. Every edition and word analysis it was made from is credited in its rights.json: https://huggingface.co/datasets/GoLearn/language-store/blob/97d6c625f1813480a838b44014da71e8fb9ee9e3/lexicon/el/occurrences/rights.json. A count marked “likely” comes from a method not checked on that text, and a “possible” place may be another word.
- **Fonts:** EB Garamond and the other faces under `fonts/`, SIL Open Font License 1.1 (fonts/FONTS.md and the licence files beside it).
- **Print-verified corrections:** 1, each restoring the printed edition's reading where the transcription misread it, read twice from the page image, marked in the text and listed in [CORRECTIONS.md](CORRECTIONS.md). The transcription files themselves are unchanged.

## Rights

- Printed editions, as the rights record gives them:
  - Ajax, Electra, Philoctetes, Trachiniae: the printed edition is treated as in the public domain in the United States because it was first published in 1913, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919).
  - Antigone, Oedipus at Colonus, Oedipus Tyrannus: the printed edition is treated as in the public domain in the United States because it was first published in 1912, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919).
- Transcription: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), as above.
- This is the project's own evidence, not legal advice; no lawyer has reviewed it.

## Statement of changes (as in the reader)

The Greek transcription is shared by the Perseus Digital Library (canonical-greekLit) under CC BY-SA 4.0; this reader’s text files are shared under the same licence. Changes: the transcription’s TEI XML was cut into the edition’s numbered lines for this reader, with the editor’s deletions, supplements and gaps shown as [ ], ⟨ ⟩ and ⟨…⟩. In this reader, 1 place, in Trachiniae: a reading of the transcription was corrected against the printed edition, where the transcription misread it. No word of the other works was changed. Each corrected place is marked in the text and listed under “View sources” with the transcription’s reading, the printed reading, the printed page and line and the scan, and in the correction log shipped with this reader (provenance/CORRECTIONS.md). These changes are not endorsed by the distributor.

## Limits stated by the reader

This reader adds no translation, commentary or apparatus. Line numbers are the transcription’s own: some numbers are skipped (Antigone has 1,257 lines numbered up to 1,353) and some lines carry a letter (394a); no line of the transcription is left out where a number is skipped. Nothing here has been reviewed by a specialist. Rights, as this project’s record states them: each printed edition is treated as in the public domain in the United States because it was first published before 1931, and as out of copyright where protection runs for the editor’s life and 70 years (the latest editor died in 1919). The digital transcription is shared under CC BY-SA 4.0. This is the project’s own evidence, not legal advice, and no lawyer has reviewed it. Each work’s upstream repository, file name, CTS URN and file checksum are in the full source record; the upstream commit is not recorded for any work. Not in this reader: Ichneutae, held back because only 99.41% of its words could be matched between the two copies of the transcription that were compared.

## Not in this reader

- sophocles-ichneutae-grc: held back: only 99.41% of its words could be matched between the two copies of the transcription that were compared

## Works

### Ajax (Αἴας)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg003.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 2. London and New York: William Heinemann Ltd. and The Macmillan Company, 1913.
- The edition as the transcription's header states it: Sophocles Sophocles Ajax. Electra. Trachiniae. Philoctetes Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1913 2 The Loeb classical library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg003.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg003.perseus-grc2.xml`, SHA-256 `e28f7bbb18c0507ddf269973dd343abd171655a3c4e5f7f9981edb76066152a4`
- Rights: treated as in the public domain in the United States because it was first published in 1913, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 0

### Antigone (Ἀντιγόνη)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg002.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 1. London and New York: William Heinemann Ltd. and The Macmillan Company, 1912.
- The edition as the transcription's header states it: Sophocles Sophocles Oedipus the king. Oedipus at Colonus. Antigone Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1912 1 The Loeb classical library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg002.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg002.perseus-grc2.xml`, SHA-256 `31c8406f7bc42d29f782b18a0df577785c42609b64a967f1b93667b4f6cbb866`
- Rights: treated as in the public domain in the United States because it was first published in 1912, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 0

### Electra (Ἠλέκτρα)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg005.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 2. London and New York: William Heinemann Ltd. and The Macmillan Company, 1913.
- The edition as the transcription's header states it: Sophocles Sophocles Ajax. Electra. Trachiniae. Philoctetes Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1913 2 The Loeb classical library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg005.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg005.perseus-grc2.xml`, SHA-256 `1b47ef2b4e9a6864db802e9ed8640566a42a3c119e046c29473706dcafaf15f0`
- Rights: treated as in the public domain in the United States because it was first published in 1913, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 0

### Oedipus at Colonus (Οἰδίπους ἐπὶ Κολωνῷ)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg007.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 1. London and New York: William Heinemann Ltd. and The Macmillan Company, 1912.
- The edition as the transcription's header states it: Sophocles Sophocles Ajax. Electra. Trachiniae. Philoctetes Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1912 1 The Loeb classical library Internet Archive
- The catalogue record and the transcription’s header disagree: the header names the contents of volume 2 (1913) but gives the year 1912 and volume 1; the catalogue record places this work in volume 1, 1912. The citation above follows the catalogue record; the header is shown as it stands.
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg007.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg007.perseus-grc2.xml`, SHA-256 `002bbaf1da3a8ac2392c406e1fc7646d2616e02b00ed16ca710ed24b8c698c2c`
- Rights: treated as in the public domain in the United States because it was first published in 1912, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 0

### Oedipus Tyrannus (Οἰδίπους Τύραννος)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg004.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 1. London and New York: William Heinemann Ltd. and The Macmillan Company, 1912.
- The edition as the transcription's header states it: Sophocles Sophocles Oedipus the king. Oedipus at Colonus. Antigone Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1912 1 The Loeb classical library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg004.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg004.perseus-grc2.xml`, SHA-256 `d1f731cc8a9adda54898c59d52c5f1da818a7b5704987357cfd472469e51025d`
- Rights: treated as in the public domain in the United States because it was first published in 1912, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 0

### Philoctetes (Φιλοκτήτης)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg006.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 2. London and New York: William Heinemann Ltd. and The Macmillan Company, 1913.
- The edition as the transcription's header states it: Sophocles Sophocles Ajax. Electra. Trachiniae. Philoctetes Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1913 2 The Loeb classical library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg006.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg006.perseus-grc2.xml`, SHA-256 `7d4d8e47fefbadfe96567f179976d5d81ef3b462a568d955c5e0437d7e38d920`
- Rights: treated as in the public domain in the United States because it was first published in 1913, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 0

### Trachiniae (Τραχίνιαι)

- CTS URN: `urn:cts:greekLit:tlg0011.tlg001.perseus-grc2`
- Printed edition: Francis Storr, editor. Sophocles, volume 2. London and New York: William Heinemann Ltd. and The Macmillan Company, 1913.
- The edition as the transcription's header states it: Sophocles Sophocles Ajax. Electra. Trachiniae. Philoctetes Francis Storr London New York William Heinemann Ltd. The Macmillan Company 1913 2 The Loeb classical library Internet Archive
- Transcription: PerseusDL/canonical-greekLit (https://github.com/PerseusDL/canonical-greekLit), file `tlg0011.tlg001.perseus-grc2.xml`; the upstream commit is not recorded, so the file is identified by its SHA-256
- File `tlg0011.tlg001.perseus-grc2.xml`, SHA-256 `96ff52363219b10a5561e118de24fee4aa1c6cb1bb157286ec2f3dd5be0e7df7`
- Rights: treated as in the public domain in the United States because it was first published in 1913, before 1931; out of copyright where protection runs for the editor's life and 70 years (the latest editor died in 1919)
- Corrected readings: 1 (line 861: ἐφάνη → ἐφήνη; see CORRECTIONS.md)

## Changes

The transcription's TEI XML was cut into the edition's numbered lines for this reader: the edition's own deletions, supplements and gaps are shown as [ ], ⟨ ⟩ and ⟨…⟩, never applied; the corrected readings above are marked. No other word was changed. The changed files are offered under the licence of their source, CC BY-SA 4.0. These changes are not endorsed by the source's makers.
