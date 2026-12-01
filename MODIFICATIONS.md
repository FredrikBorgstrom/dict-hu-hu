# ABCx3 modifications

This repository contains a modified word-list distribution derived from
Magyar Ispell 1.9 by László Németh and Ferenc Godó. The original project is
available at <https://github.com/laszlonemeth/magyarispell>.

The modifications are distributed under the Mozilla Public License 1.1. The
complete license is in `COPYING.MPL`.

## Change history

- **2026-12-01 (player feedback):** Added `fagyis` (213 surfaces, after the
  `csokis` paradigm) and `flex` (241 surfaces, after the `szex` paradigm) as
  reviewed surfaces, on Webcorpus evidence. Evidence:
  `lexical_corrections/2026-12-01-fagyis-flex.md`. Published to all three
  Hungarian modes (`flex` forms not in classic, which has no X tile).

- **2026-12-01 (tile segmentation fix, generator 1.4 / mixed 2.1):** Fixed
  four causes of wrong physical tiles at compound and suffix seams, found by
  the dictionary-proposal validation. (1) `cssz`, `zssz` and `szzs` are two
  whole digraphs, never a shortened double after a letter it would complete:
  `kulcsszó` is K U L CS SZ Ó, `varázsszó` V A R Á ZS SZ Ó. (2) A lemma counts
  as evidence only up to where its spelling leaves the word's: the verb `sül`
  no longer turns the SZ of `szétsült` into S Z. (3) A lemma's tiles are chosen
  with its own morphology, so `szászsága` follows `szászság` (SZ Á SZ S).
  (4) A word that starts with its lemma keeps the lemma's tile breaks before
  any shortened-double reading: `spiccszerű` is S P I C C SZ. Remaining ties
  use reviewed words the surface starts with (`cipész` in `cipészség`) before
  byte order. No surfaces change; 55 words of up to 10 letters and 456 up to
  12 letters change tiles. Their wrong arrangements and K U L C SZ SZ Ó-style
  compatibility aliases are dropped (Fredrik's decision, 2026-12-01). Not
  yet published.

- **2026-11-28 (player feedback):** Removed the exact surface `co`, which is
  not a Hungarian word; it came only from morphdb.hu as an interjection and is
  absent from the Magyar Ispell dictionary. Evidence:
  `lexical_corrections/2026-11-28-co.md`. Published to all three Hungarian
  modes.

- **2026-11-23 (native review):** Removed the exact surfaces `gyűl` and
  `fűl`, the bare forms of the ik-verbs `gyűlik` and `fűlik`, which a native
  speaker confirmed are not standard without `-ik`. Every other form of both
  verbs stays, as do the prefixed verbs. Evidence:
  `lexical_corrections/2026-11-23-gyul-ful.md`. Published to all three
  Hungarian modes.

- **2026-11-22 (reviewed-surface correction):** Added `kresz` (lowercase use of
  the initialism KRESZ, the Hungarian Highway Code) with its ordinary nominal
  inflections and the compound `kreszvizsga` with its short inflections, 239
  surfaces, after a player report. 149 have up to 10 letters; 90 have 11 or 12
  letters and enter only the 12-letter graph sources, for which reviewed
  additions may now be up to 12 letters long. Evidence:
  `lexical_corrections/2026-11-22-kresz.md`. Published to all three Hungarian
  modes.

- **2026-11-17 (words of up to 12 letters in graphs):** Added the graph
  sources `output/hungarian_hu_hu_ispell_max12.txt` (5,492,502 words) and the
  matching classic and mixed tile lists (`*_max12.tsv`), built by
  `build_long_graph_sources.py` with the unchanged generator, evidence and
  review policies and only the length cap raised from 10 to 12. Every word
  of up to 10 letters is exactly the 10-letter list, which older apps keep
  downloading; 3,312,853 words of 11 or 12 letters are added (for example
  `fókuszáltak` and `elkészülésük`, reported by a player). The lemma index
  gains their mappings with all existing lines unchanged. Published as the
  standard, classic and mixed graphs for apps that read graphs.

- **2026-11-16 (player feedback, native review):** Removed the exact surfaces
  `pitiz`, `aló`, `asz`, `rézi`, `nyí`, `fűk` and `esz`, confirmed by a native
  speaker after a player report; `rézi` also withdraws its 35 nominal
  inflections, 42 forms in total. Evidence:
  `lexical_corrections/2026-11-16-player-feedback-removals.md`.
  Published to all three Hungarian modes.

- **2026-11-13 (native review of held -i adjectives):** A native speaker
  confirmed 29 of the 59 held bases, which stay. The other 30, and
  `odahazai`, `legeleji` and `hóolvadási`, are removed: 53 exact surfaces,
  397 forms withdrawn. Evidence: `lexical_corrections/2026-11-12-rare-i-adjectives.md`.
  Published to all three Hungarian modes.

- **2026-11-12 (reviewed-surface removals):** Removed rare place/time `-i`
  adjectives that Magyar Ispell attaches to almost any noun (`cími`, `híri`,
  `kíni`), when the base adjective has fewer than five quality-4 Webcorpus
  occurrences and a word-by-word review found no real use: 4,523 exact
  surfaces, withdrawing 15,179 forms in total. Real words, held words,
  reviewed additions and homographs with an ordinary reading are kept.
  Evidence and scope: `lexical_corrections/2026-11-12-rare-i-adjectives.md`.
  Published to all three Hungarian modes.

- **2026-11-08 (reviewed-surface correction):** Added `kombó`, English
  "combo", with 206 ordinary nominal inflections, the adjective `kombós` and the
  compound `gitárkombó`, through the existing reviewed-surface path. Neither
  analyser nor the spelling adviser knows the lemma; Webcorpus attests it.
  Preserve all other vocabulary and policies. Evidence and scope:
  `lexical_corrections/2026-11-08-kombo.md`. Published to all three Hungarian modes.

- **2026-11-06 (exact-surface correction):** Added `fázókat`, English
  "people who are cold" in the accusative plural, through the existing
  reviewed-surface path. Preserve all other vocabulary and policies. Evidence
  and scope: `lexical_corrections/2026-11-06-fazokat.md`. Published to all three Hungarian modes.

- **2026-10-17 (anaphoric -é possessives):** Accept the simple anaphoric
  possessive `-é` (for example `molyé`, English: "the moth's") and one
  ordinary case ending on independently accepted source nouns, when morphdb.hu
  independently recognizes the form. The `-ul/-ül` essive, plural, owner and
  familiar `-ék` stacks keep their existing gates. Provenance is written to
  `anaphoric-possessive-evidence.tsv.gz`; the candidate adds 113,778 forms and
  removes nothing beyond the separately prepared `molyné` correction.

- **2026-10-17 (exact-surface corrections):** Added `csúr`, an archaic variant
  of `csűr` (English: "twist, wring"), and excluded `molyné` (the wife-name
  derivation of `moly`), which also withdraws its 86 dependent inflections.
  See `lexical_corrections/2026-10-17-csur-molyne.md`.

- **2026-10-16 (local exact-headword correction):** Added `rex`, a publisher-listed
  Hungarian common noun absent from both pinned analyzers, to the portable
  curated surface additions. It does not license an inflection family or
  change the classic tile alphabet. Evidence and release scope are documented
  in `lexical_corrections/2026-10-16-rex.md`; remote publication is separate.

- **2026-09-28 (restricted plural-possession release):** Replaced the proposed
  404,258-word expansion with its exact 164,271 reference-supported additions.
  Pinned the original scope, decisions and supported inventory in source;
  deferred 239,987 words in both evidence-build passes and blocked stale
  candidates at promotion. Retained the published baseline, rebuilt all human
  word lists and definition mappings, and made exact review-set equality a
  release check. Deferred words are not classified as linguistically invalid.

- **2026-09-28 (local validation tool):** Added a standalone, cached, offline-capable
  reviewer for plural-possessive candidates. Cross-checks saved generator proof
  against published noun paradigms and a bounded set of common case endings;
  writes supported, pending and excluded lists with per-word provenance. Added
  a double-click launcher, source hashes, documentation and offline regression
  tests. It does not change or publish runtime dictionaries. The small reference
  fixture and reference-derived reports carry separate Wiktionary attribution.

- **2026-09-27 (plural possessions):** Extended the existing source-licensed,
  corroborated possessive rules to multiple possessed objects. This covers
  all six owner forms of accepted nouns and accepted nominal derivations,
  including `rügyeik` (English: “their buds”). Kept source flags, reviewed
  removals, anaphoric and restricted case-stack gates, bounded expansion,
  and length limits. Updated the derived-analysis cache schema and added
  family, negative-control, source-evidence and release-retention checks.

- **2026-09-27 (mixed X/Y segmentation):** Generalized the existing canonical
  tokenizer to explicit inventories while preserving classic output. Mixed
  generation now resolves words excluded from the classic alphabet using the
  same morphology and boundary evidence. Added mixed-only pronunciation
  boundaries and overrides, strict ambiguity checks, and a failure instead of
  character-only fallback for missing multigraph analyses. Preserved every
  existing word and arrangement; added 865 human arrangements and 23 seed
  arrangements, with source hashes, retention checks, and regression coverage.

- **2026-09-23 (derived possessive follow-up):** Extended ordinary possessive
  coverage to independently accepted derived nouns and nominal adjective uses.
  Require an exact source-licensed anchor path and identical lexical derivation
  in morphdb.hu for anchor and inflection. Preserve existing exclusions, bounded
  expansion and length limits; publish matching path provenance and regression
  coverage for the reported surfer family plus dancer and runner families.

- **2026-09-23 (ordinary possessives):** Distinguished multiple owners from
  multiple possessed objects in nested morphology. Added source-licensed
  possessives of independently accepted common nouns without an exact-surface
  corpus gate, corroborated against the same lemma in morphdb.hu. Preserved
  the existing plural-possession, anaphoric, derivation, prefix, source-flag,
  temporal-suffix, and reviewed-removal checks. Invalidated stale morphology
  caches and added source-provenance, regression tests, and release verification.

- **2026-09-16 (suffix continuations):** Fixed ordinary inflections after an
  explicitly licensed suffix continuation, including `fáj → fájó → fájót`.
  Expansion is bounded to two suffix steps and retains intermediate-word,
  source-flag, proper-name, corpus, and reviewed-removal checks. Added
  evidence handling for inflections of already accepted derived words, so a
  verb-root analysis does not incorrectly reject an ordinary plural or case.
  Retained stricter possessive/prefix rules and surface-only review scope.
  Added isolated build directories, regression tests, and a release comparison that checks
  every addition with Hunspell and preserves prior words, definition mappings,
  and physical-tile arrangements.

- **2026-09-05 (native review):** Added 572 exact surface forms following
  native lexical review, pinned Magyar Ispell analysis, and clean Webcorpus
  corroboration. Recorded source-derived definition mappings in a portable
  review manifest; retained every existing mapping and word. Corrected the
  narrow `hm` interjection false rejection, kept abbreviation exclusions, and
  prevented surface approvals from expanding unreviewed inflection families.
  Regenerated classic physical-tile spellings with 568 additions, preserving
  all existing arrangements and enforcing all applicable permissioned boundaries.

- **2026-09-05:** Separated existing-word retention from external-compound
  admission, preserved promoted admission provenance, and added checksum-verified
  baseline recovery. Added regressions for the 42 valid published surfaces
  incorrectly caught by the compound-only filter; explicit removals and source
  safety exclusions remain authoritative.

- **2026-03-07:** Added the initial reproducible ABCx3 processor and generated
  standalone lowercase gameplay word list.
- **2026-08-17:** Added pinned-source verification, Hungarian Webcorpus
  evidence filtering, source audit records, quality reports, and the
  surface-form-to-lemma index used for definition lookup.
- **2026-08-18:** Refined source-metadata handling and gameplay-oriented word
  decisions while retaining ordinary valid inflections.
- **2026-08-27:** Promoted the evidence-scored list used by ABCx3, incorporated
  traceable community-reviewed additions and removals, strengthened filtering
  of high-risk generated forms, and regenerated the matching audit and lemma
  artifacts.

The detailed current processing rules, source versions, checksums, output
contents, and reproduction commands are documented in `README.md`,
`output/audit.json`, and the processing scripts in this repository. Git history
provides the corresponding file-level changes for each dated revision.

# 2026-08-28 — Optional classic Hungarian physical-tile lexicon

- Added a separately generated canonical tile-token artifact for the classic
  100-tile Hungarian distribution, including CS, GY, LY, NY, SZ, TY, and ZS as
  one board tile each.
- Preserved the existing surface word output unchanged.
- Added deterministic morphology-aware segmentation, shortened-doubling rules,
  reviewed overrides, exclusions, collision reporting, and reproducible audit
  checksums.

# 2026-08-29 — Gameplay-reported Hungarian surface removal

- Removed the exact unattested surface `cöcögd` after it was reported from game
  5863, while retaining the documented lemma `cöcög` and its other accepted
  forms.
- Regenerated both the standard Hungarian output and the classic physical-tile
  lexicon from the same reviewed override decision.

# 2026-09-02 — Compound-aware classic tile segmentation

- Preserved explicit Magyar Ispell `hy:` compound and morpheme boundaries in
  the classic physical-tile lexicon and propagated lemma boundaries to
  accepted inflected forms.
- Prevented CS, GY, LY, NY, SZ, TY, and ZS tiles, as well as shortened doubled
  multigraph spellings, from crossing an authoritative boundary.
- Added regression coverage for `mézsör` (`M | É | Z | S | Ö | R`), its
  inflections, `házsor`, `ősszülő`, and the non-compound control `gázsi`.

# 2026-09-02 — Permissioned CsiSza boundary evidence

- Added 931 physical-tile boundary annotations created by Attila (`betuTboy`),
  used with his written permission for ABCx3 dictionary validation and
  improvement.
- Kept CsiSza strictly as supplemental segmentation evidence: no CsiSza entry
  can add a word to the ABCx3 lexicon.
- Corrected compound and suffix boundaries not distinguished by the Magyar
  Ispell metadata alone, including `köz_ség`, `nehéz_ség`, and `egész_séges`.
- Excluded classic-mode spellings such as `cit_y`, `n_ylon`, and `zlot_y` when
  their correct segmentation requires a standalone tile unavailable in the
  classic ABCx3 bag.
- Added a checksum-pinned importer, provenance metadata, audit counts, and
  regression coverage for the supplemental source.

# 2026-09-03 — External compound-headword inflections

- Added the player-reported plural `őzgidák` through the traceable community
  override after confirming it as the plural of the accepted headword
  `őzgida` in Magyar Ispell, morphdb.hu, and the clean Webcorpus partition.
- Extended the evidence generator to discover strongly attested surfaces that
  Magyar Ispell accepts and admit them only when morphdb.hu independently
  confirms a safe inflection of an already accepted external headword that
  Magyar Ispell explicitly analyzes as a compound.
- Preserved the confirmed external headword in the promoted surface-to-lemma
  index instead of self-mapping newly discovered inflections.

# 2026-09-04 — Correct physical tiles for shortened doubles

- Corrected all seven shortened doubled digraphs to use their literal written
  physical tiles, including `petty` as `P | E | T | TY`.
- Preserved compound/morpheme boundary decisions and all 845,551 accepted
  surfaces. Retained every prior key/surface pair as either a preferred row or
  a compatibility alias, adding 12,056 corrected arrangements without removing
  any previously accepted placement.
- Kept the source artifact preferred-only and added deterministic runtime
  alias sections, audit counts, and regression tests for all seven cases.
