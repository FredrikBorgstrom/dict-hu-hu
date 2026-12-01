# Reviewed-surface correction: fagyis and flex

Prepared and published on 1 December 2026 at Fredrik's request after two
player reports from the same player (ABCx3 beta feedback, 25 October and
1 December 2026), to the production Hungarian standard, classic and mixed
dictionaries (lexicon versions 86, 75 and 77).

- `fagyis` is the colloquial -s derivative of `fagyi` ("ice cream", itself
  colloquial and accepted). The player explained that it names the place
  where ice cream is sold and describes something stained with ice cream
  (`fagyis lett a pólóm`, "my T-shirt got ice cream on it"); common phrases
  are `fagyis kocsi` ("ice-cream van") and `fagyis kanál` ("ice-cream spoon").
  The same class is already accepted: `csokis` and `sütis`.
- `flex` is the everyday Hungarian word for an angle grinder (standard
  `sarokcsiszoló`), as in `flexszel vágta el` ("cut it with an angle grinder").

Admit 454 exact reviewed surfaces through the existing reviewed-surface path:
213 for `fagyis` and 241 for `flex`. 280 surfaces have up to 10 letters and
enter the text lists and graphs; 174 have 11 or 12 letters and enter only the
12-letter graph sources.

## Evidence

Neither pinned analyser generates either lemma, so the admission rests on the
pinned Webcorpus 2.2 frequency list. Counts are (complete, quality-40,
quality-8, quality-4), lowercase only:

| Surface | Counts |
| --- | --- |
| fagyis | 170, 167, 102, 41 |
| fagyisnak | 7, 7, 7, 0 |
| fagyisra | 6, 6, 1, 1 |
| fagyist | 5, 5, 2, 0 |
| fagyishoz | 4, 4, 4, 2 |
| flex | 1170, 273, 122, 46 |
| flexszel | 31, 29, 17, 12 |
| flexet | 17, 17, 10, 8 |
| flexek | 7, 7, 2, 1 |
| flexen | 3, 2, 0, 0 |

The lemmas' 41 and 46 quality-4 occurrences exceed the ten-occurrence gate the
build uses for morphdb.hu headwords missing from Magyar Ispell (`kombó` was
admitted with 16). For comparison, the accepted `csokis` has 240 and `sütis`
18. Compounds such as `fagyiskocsi` (6, 6, 6, 3) and the verb `flexel`
(14, 14, 8, 5) are not admitted.

## Inflections

- `fagyis`: the forms the current 12-letter list accepts for the analogous
  back-vowel `csokis` (216 surfaces), applied to `fagyis` (`csokissal` →
  `fagyissal`, `csokisok` → `fagyisok`, `csokisak` → `fagyisak`). The
  comparatives `-abb` and `-abbik` and the adverb `-an` are excluded.
- `flex`: the nominal forms the current dictionary maps to the analogous
  front-vowel `szex` (492 surfaces), applied to `flex` (`szexszel` →
  `flexszel`, `szexszé` → `flexszé`). The derivational branches `szexes…`,
  `szexi…`, `szexmentes…` and `szexféleség`, and the unrelated `szext`, are
  excluded; `flexig` is admitted after `szexig` (which shares the excluded
  `szexi` prefix).

No admitted surface was already in any list. The full list and the corpus rows
are archived in
`/Users/fredrik/Documents/abcx3_dictionaries/artifacts/Fagyis Flex Addition 2026-12-01/`.

## Scope

Record the surfaces in both the portable `gameplay_overrides.json` and the
parent `_community_overrides/hungarian_hu_hu_ispell/` decision register.
This approves exact surfaces only. It does not license other derivations or
compounds, other colloquial `-s` words or brand names, or relax a general gate.

Tiles: `fagyis` contains the digraph `gy`; both tile modes spell F | A | GY | I | S,
and the mixed lexicon also keeps the split G | Y spelling. The classic tile
inventory has no X, so `flex` and its forms stay out of the classic list, as
for `rex`; the mixed spelling is F | L | E | X. Definition lookup maps each new
surface to itself, as for other reviewed additions without a source analysis.
