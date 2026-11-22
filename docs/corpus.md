# Corpus archives: unpack or stream

An experimental [tuple recipe layer](../recipes/README.md) includes Halfar's
N=14 word. Its wrapper emits SPRA directly into the existing streaming decoder;
the recipes and their tooling live in `recipes/`. See its benchmark report for
storage, memory, runtime, and validation limits.

To decompress any folder recursively into text files, preserving its subfolders:

```sh
# Write .txt files beside the archives throughout words/9.
bash tools/decompress-folder.sh words/9

# Optional: write to a separate new directory instead.
bash tools/decompress-folder.sh words/9 build/decoded-n9
```

With no output argument, existing text files are skipped and archives stay in
place. A separate output directory must be new and outside the source folder. The script
decodes SPRA and BPE files, decompresses `.txt.xz` and collection `.tar.xz`
archives, and copies existing `.txt` files. Sources are preserved. Completed
files remain if a later archive fails; incomplete decoded files are removed.

Halfar's N=14 construction is stored at
`words/14/93904804425/superpermutation-14-93904804425-halfar.spra.xz`.
Its 93,904,804,425 symbols occupy **9,679,980 bytes** with six-bit SPRA and
`xz -6e`. Four-bit encoding fails at symbol 50,200,997 (copy distance 6 is
outside its N=14 range). The generator emitted one-based `123456789ABCDE`
directly into the encoder; no raw 94 GB file was saved.

Source: [Halfar's N=14 recipe](https://github.com/jhalfar/superpermutations/tree/8a306f3e0a41f8bac1381767fc8e5018ec17f436/recipes/n14),
commit `8a306f3e0a41f8bac1381767fc8e5018ec17f436`.
The original zero-based construction matched its published SHA-256.
The complete one-based decoded stream also matched the generator:
`72a881794e308805d3b3d9b7b6bc1404b18b8806a941ab80e9c66fd56736bfa0`.
Archive SHA-256:
`2a7dc748e21af86c3f27c7882497092ad8a69a73ce71846d9d4d97e0557b1d0b`.

```sh
# Stream raw symbols directly to a consumer, or redirect to save them.
bash tools/spra-xz.sh decode words/14/93904804425/superpermutation-14-93904804425-halfar.spra.xz
```

Four large N=6 collections are stored as folder archives in `words/6/872/`:

| Archive | Words | Original bytes | Archive bytes |
| --- | ---: | ---: | ---: |
| `872-nonstandard.tar.xz` | 1,024 | 894,976 | 36,740 |
| `872-tahg.tar.xz` | 4,208 | 3,677,792 | 154,852 |
| `872-treelike.tar.xz` | 42,288 | 36,959,712 | 1,251,964 |
| `872-treelike-slack1.tar.xz` | 772 | 674,728 | 22,564 |

Together, 48,292 files shrink from **42,207,208 bytes to 1,466,120 bytes**
(96.53% smaller). Archives preserve the exact original one-based text files,
including line endings, inside a folder with the collection's name. No
individual SPRA encoding is used for these collections.

`words/6/872/1/` is untouched and contains four uncompressed examples. The
1,681 words previously loose in `words/6/872/` now live in
`words/6/872/base/`, also uncompressed. Smaller N=6 collections and the N=5,
N=7, and N=8 files retain their existing formats and labels.

N=9 through N=14 use one-based `.spra.xz` words at
`words/N/LENGTH/NAME.spra.xz`: SPRA 0.2 followed by `xz -6e`.
Four-bit SPRA fields are tried first; words exceeding their range use six-bit
fields. Decode detects the width and writes normalized symbols without
whitespace or a final newline.

[`collection-archives.json`](../words/6/872/collection-archives.json) records the
N=6 sizes, counts, checksums, and verification results.
[`spra-summary.json`](../words/spra-summary.json) and
`words/spra-manifest.jsonl.xz` cover the N>=9 SPRA corpus separately.

## Almanac update: November 22, 2026

Comparing the [Almanac word API](https://superpermutations.com/api/words) with
the previous update's November 21 snapshot adds these seven record words:

| N | Record | Length | Credited author |
| --- | --- | ---: | --- |
| 12 | [W-0136](https://superpermutations.com/w/W-0136) | 522,736,406 | Tholsh |
| 12 | [W-0137](https://superpermutations.com/w/W-0137) | 522,736,195 | Jay Pantone |
| 12 | [W-0140](https://superpermutations.com/w/W-0140) | 522,736,146 | Jakub Halfar |
| 12 | [W-0142](https://superpermutations.com/w/W-0142) | 522,736,145 | Jay Pantone |
| 12 | [W-0144](https://superpermutations.com/w/W-0144) | 522,736,144 | Jay Pantone |
| 12 | [W-0146](https://superpermutations.com/w/W-0146) | 522,736,133 | Jakub Halfar |
| 13 | [W-0147](https://superpermutations.com/w/W-0147) | 6,747,788,442 | Jakub Halfar |

The update includes every newly listed strict record improvement for N<=12,
and only the shortest new N=13 record. N=14 records and ties are excluded.
All seven words use one-based SPRA 0.2 with the smallest fitting field width
and `xz -T1 -6e`. Streaming conversion avoids saving expanded word files.
Strict decoding, exact source SHA-256 checks after inverse relabeling, and
full permutation coverage checks passed for every archive.

The [November 22 manifest](../words/almanac-update-2026-11-22.json) records
attribution, source notes, download and archive hashes, one-based word hashes,
codec settings, full coverage statistics, and the omitted N=13/N=14 records.
The source data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Almanac update: November 21, 2026

The [Superpermutation Almanac](https://superpermutations.com/api/words) update
adds every missing strict record improvement dated after the last corpus
commit, `93e7a2b` (October 27, 2026; October 28 at 02:17:17 UTC), for N<=12.
It also adds just the current shortest N=13 record, W-0129. Tied words and
N=14 records are outside this update. Records already present are preserved.

| N | Added words | Shortest added length |
| --- | ---: | ---: |
| 9 | 2 | 408,717 |
| 11 | 4 | 43,930,517 |
| 12 | 10 | 522,736,409 |
| 13 | 1 | 6,747,791,494 |

The 17 downloads were decoded with the site's MIT-licensed Detour 1.0.0 tool,
relabeled from zero-based to one-based symbols, and encoded as SPRA 0.2 with
the smallest fitting field width and `xz -T1 -6e`. All conversions used pipes;
expanded words were never saved to disk. Each archive passed strict SPRA
decoding, exact length and source SHA-256 checks after inverse relabeling, and
full `paint-waste -s` coverage with no missing permutations.

Source word IDs, credited authors, notes, and original word hashes are available
through the [Almanac word API](https://superpermutations.com/api/words).
The Almanac data are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Build the SPRA decoder

Run all examples in WSL/Linux Bash from the repository root.
The shell scripts need Bash, tar, and xz. SPRA also needs the C++20 decoder.
From the repository root:

```sh
mkdir -p build
g++ -std=c++20 -O2 tools/reduced_codec.cpp -o build/reduced_codec
```

Set `SPRA_CODEC` to use a different Linux decoder executable. Only tar and xz
are needed for N=6 collections. See [WSL/Linux setup](tools.md#wsl--linux-setup).

## Unpack a collection or an alphabet

To restore one collection beside its archive:

```sh
tar -xJf words/6/872/872-treelike.tar.xz -C words/6/872
# Creates words/6/872/872-treelike/872-00001.txt, etc.
```

The expanded large collection folders are ignored by git. The `1/` and `base/`
folders remain eligible for version control.

The [Bash script](unpack-corpus.sh) creates a complete working copy of an alphabet, combining expanded archives and
existing raw words. It preserves all source files and archives, copies existing
`.txt` files, decompresses `.txt.xz` files without relabeling, and decodes
`.spra.xz` files through the wrapper. The destination must not exist and must be
outside the source `words/` tree. Failed runs remove temporary output.

```sh
# Creates build/unpacked-n6/6/872/ with all collections, 1/, and base/.
bash docs/unpack-corpus.sh 6 build/unpacked-n6

# All alphabets; default output is the ignored build/unpacked/ tree.
bash docs/unpack-corpus.sh
bash docs/unpack-corpus.sh all build/unpacked-all
```

The N>=9 SPRA portion alone expands to about 161.6 GB of symbols, plus filesystem
overhead. Choose an alphabet or stream a single word to use less disk space.

## Stream a word without extracting files

For an N=6 collection, list members and select one file with tar's `-O`:

```sh
tar -tJf words/6/872/872-treelike.tar.xz
tar -xOJf words/6/872/872-treelike.tar.xz 872-treelike/872-00001.txt

# Analyze the original text, or save it only when wanted.
set -o pipefail
tar -xOJf words/6/872/872-treelike.tar.xz 872-treelike/872-00001.txt | ./build/paint-waste -s 6
tar -xOJf words/6/872/872-treelike.tar.xz 872-treelike/872-00001.txt > build/raw-n6.txt
```

For N>=9, the [SPRA+xz wrapper](../tools/spra-xz.sh) writes **only raw word
symbols to stdout**, without a final newline. It performs both xz decompression
and SPRA decoding; `xz -dc` alone produces binary SPRA bytes.

```sh
# Raw stdout; no word file is created.
bash tools/spra-xz.sh decode words/9/408731/superpermutation-9-408731.spra.xz

set -o pipefail
bash tools/spra-xz.sh decode words/9/408731/superpermutation-9-408731.spra.xz | ./build/paint-waste -s 9
bash tools/spra-xz.sh decode words/9/408731/superpermutation-9-408731.spra.xz > build/raw-n9.txt

# The wrapper also accepts an archive through stdin.
cat words/9/408731/superpermutation-9-408731.spra.xz | bash tools/spra-xz.sh decode -
```

Check the pipeline's exit status before using redirected output. See the
[codec guide](spra.md) for encoding options and format limits.
