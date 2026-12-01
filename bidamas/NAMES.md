# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `shuusei` | `contains_claim?` | `retsu::contains` | 0.1.1 |
| `shuusei` | `contains_pair?` | `retsu::contains` | 0.1.1 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `shuusei` | 修正 | amendment — declared data amended without being edited: put a value at a dotted path, delete it, merge into it, upsert a list element by key, and amend a keyed set of objects (Kubernetes by `object_key`) by judged patch entries that are refused alone when the op is bad, the target is absent or a path was already taken | 2026-10-22 | KEEP | The plain noun for the subject (修正 = amendment, correction; also the word for a software patch). Swept 2026-10-22 with `rg --no-ignore -w -i` over the whole corpus, controls firing (`shikumi` 1836 files, `caixa` 138 dirs): `shuusei` 0 files, 0 repo dirs, 0 design docs, 0 `keywords.tlisp` rows; neighbours `shusei`, `shuuzen`, `shuuri`, `shuukei`, `shuusai` all 0; `shuugou` shares the `shuu` prefix and means "sets". **`tsugi` (継ぎ, a patch or mend) was the first choice and was rejected on the sweep:** its stem is the claimed `tsugime` (継ぎ目, the seam), one syllable away and an adjacent sense, which is the confusable-neighbour trap `naming` records. Generic by design: Kubernetes is one keying function, so Flux values and Terraform JSON are amended by the same calls. |
