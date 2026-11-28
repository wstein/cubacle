# Licensing and provenance

cubacle is distributed under the **GNU Affero General Public License,
version 3 or (at your option) any later version** (`AGPL-3.0-or-later`).
The full text is in [`LICENSE`](LICENSE).

## Third-party origin

The 3x3 solver core is a Rust port of [min2phase](https://github.com/cs0x7f/min2phase)
by Chen Shuang, originally published as
[min2phase_rust](https://github.com/cs0x7f/min2phase_rust) under the MIT License.
That grant is retained unmodified in [`LICENSE-MIT`](LICENSE-MIT); its copyright
and permission notice must stay with every copy of the code derived from it.
MIT is compatible with AGPL, so the combined work is offered under the AGPL
while the original portions remain available under their MIT terms.

| Component | Upstream | Upstream license | Terms of this work |
| --- | --- | --- | --- |
| 3x3 two-phase core (`src/engines/three/`) | cs0x7f/min2phase_rust | MIT | AGPL-3.0-or-later, MIT notice retained |
| Worker pool (`src/engines/three/pool.rs`), batch/parallel/pattern APIs | original work | — | AGPL-3.0-or-later |
| 5x5 five-phase search (`src/engines/five/`, ported from `src/*.java`; the parallel search, cache and solver adapter are new) | cs0x7f/cube555 (Chen Shuang) | GPL-3.0 or MIT, MIT taken | AGPL-3.0-or-later, MIT notice (2023) in `LICENSE-MIT` |
| Reduction building blocks (`src/reduction/`: `bfs.rs`, `hashed.rs`, `nibbles.rs`, `comb.rs`, `ida.rs`) and the table spaces (`src/engines/five/spaces.rs`) | `Util.PruningTable` (`bfs.rs`, `hashed.rs`, `nibbles.rs`), the coordinate helpers of `Util` (`comb.rs`) and `PhaseSearch` (`ida.rs`) of cs0x7f/cube555, ported and reorganized; the parallel build, cache (`cache.rs`) and parallel runner (`par.rs`, the parallel part of `ida.rs`) are new | MIT, same as above | AGPL-3.0-or-later, MIT notice (2023) in `LICENSE-MIT` |
| 4x4 reduction engine (`src/engines/four/`, ported from `src/*.java`; the parallel search, the 3x3 hand-off through the `Solver` trait and the validation are new) | [cs0x7f/TPR-4x4x4-Solver](https://github.com/cs0x7f/TPR-4x4x4-Solver), Java | MIT or GPL-3.0-or-later, both offered in its README | MIT option taken; AGPL-3.0-or-later with the MIT notice below retained |
| 6x6 and 7x7 reduction engine (`src/engines/dwalton/`, ported from the Python and C sources of the reference solver; the table generation, cache, parallel search and the 3x3 hand-off through the `Solver` trait are new) | [dwalton76/rubiks-cube-NxNxN-solver](https://github.com/dwalton76/rubiks-cube-NxNxN-solver), Python and C | MIT, Copyright (c) 2019 Daniel Walton | AGPL-3.0-or-later with the MIT notice (2019) in `LICENSE-MIT` retained; each ported file names its origin |
| Orbit64 state codec (`src/notation/orbit64/`) | wstein/flix-orbit64 (Flix) | Apache-2.0, Copyright 2026 Werner Stein | AGPL-3.0-or-later; Rust re-implementation of the format and of the slot tables in `Orbit64.Net`, same author as cubacle; each file names its origin |
| Orbit64 V2 state codec and facelet bridge (`src/notation/orbit64/v2/`) and their vectors (`tests/fixtures/orbit64_v2.txt`, `tests/fixtures/orbit64_v2_facelets.txt`, `tests/fixtures/orbit64_v2_picture_facelets.txt`, `tests/fixtures/orbit64_v2_slots.txt`) | wstein/flix-orbit64 (Flix), `FORMAT-V2.md`, `FORMAT-V2-SLOTS.md`, `src/Orbit64/V2/`, `test/TestV2VectorData.flix`, `test/TestV2FaceletData.flix`, `test/TestV2FaceletPictureData.flix` | Apache-2.0, Copyright 2026 Werner Stein | AGPL-3.0-or-later; Rust re-implementation of the draft V2 format, test data copied from the owner's own library by `tools/orbit64_v2_fixture.jl`, `tools/orbit64_v2_facelet_fixture.jl`, `tools/orbit64_v2_picture_fixture.jl` and `tools/orbit64_v2_slots_fixture.jl`; each file names its origin |
| Canonical form vectors (`tests/canonical_vectors.txt`, `src/canonical/`) | wstein/flix-orbit64 v0.9.0 (Flix), `test/TestCanonicalVectors.flix`, `test/TestCanonical.flix` | Apache-2.0, Copyright 2026 Werner Stein | AGPL-3.0-or-later; sizes other than 5 are copied from that library, and the Rust code follows its reference `Orbit64.Canonical`. The 5×5 expected tokens were rewritten in this repository with `orbit64::encode` of the same cubes; they are not the v0.9.0 strings |
| Synthetic face generator (`docs/specs/synthetic-face.md`, `src/synthetic/`) | wstein/cube-assembler, `docs/synthetic-face-generator-spec.md` and `src/core/vision/SyntheticFace.res` (ReScript prototype) | MIT | AGPL-3.0-or-later; the draft is copied with American spelling; the Rust code follows its frame points and deviates where the page says so |

The port of `cs0x7f/cube555` (README: GPLv3 and MIT, both by Chen Shuang) takes the MIT
option. Each ported file starts with a header naming the Java file it comes from, and the
MIT notice is in `LICENSE-MIT` beside the one of min2phase_rust. `flix-cube-solvers` is
GPL-3.0 and `cube-solvers` is MIT; neither is used.

Ports added later record their upstream, license and the option
taken in this table before they land.

## TPR-4x4x4-Solver (MIT option)

The 4x4x4 engine is a Rust port of the three-phase reduction solver
`cs0x7f/TPR-4x4x4-Solver`, which implements Tsai's 4x4x4 algorithm. Its README
offers the code under the GPLv3 or under the MIT license; this work takes the
MIT option. Two of its source files (`Search.java`, `MainProgram.java`) also carry
a 2014 header that names only the GPL-3.0-or-later. The 3x3x3 part of that solver
is not ported: the injected `Solver` trait replaces it. Every ported file
names the Java file it derives from and keeps this notice:

    Copyright (c) 2023 Chen Shuang

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.

## Label glyph outlines (SIL Open Font License 1.1)

The move labels and the `2x` mark of the icons can be drawn from glyph outlines
of Quicksand Bold, converted to polygons and embedded as Rust data
(`src/render/glyphs/quicksand.rs`, written by `tools/embed_glyphs.py`). No font
file is shipped and no font is loaded at run time. Only the characters
`0123456789URFDLBwxyz'` are embedded. Under the OFL 1.1 these embedded outlines
are derived glyph data, not a font program: they are not offered or named as a
font, and the Reserved Font Name "Quicksand" is not used for any product. The
file names its origin; the license text is kept in
[`licenses/OFL-Quicksand.txt`](licenses/OFL-Quicksand.txt).

| Font | Upstream | License | Copyright line | License text |
| --- | --- | --- | --- | --- |
| Quicksand (Bold, instance of the variable font) | <https://github.com/andrew-paglinawan/QuicksandFamily>, taken from [google/fonts](https://github.com/google/fonts) at commit `45e3d5269e4a17d823f6d84470bc084dc5ae46f6`, `ofl/quicksand/Quicksand[wght].ttf` | OFL-1.1, Reserved Font Name "Quicksand" | Copyright 2011 The Quicksand Project Authors | [`licenses/OFL-Quicksand.txt`](licenses/OFL-Quicksand.txt) |

## Fixed-frame Cubistry print fixture (AGPL-3.0-or-later)

`tests/fixtures/fixed_frame/blank.print.json` is the unmodified `printing` array
extracted from [wstein/cubistry](https://github.com/wstein/cubistry),
`research/hsm-counter/blank/witness.json` at commit
`8a85fd8c93f6d0305174e63767bda366cae7544b`. Source SHA-256:
`13eea2a1ad88561775158a70633b80e25d06f883e42d44aafb4e6808699be47b`.
The source repository licenses this research data under AGPL-3.0-or-later.
Only the JSON array was extracted and formatted; its sticker identities, body
bindings, vectors, images and extra `slot` fields are unchanged. Extracted bytes
SHA-256: `a80d1bed4b50651e0821d1a485194a94724db51669c6b2a4de757a30debc8029`.
The fixture checks geometry and serialization interoperability; it is not a
solver-output snapshot and does not assert proof acceptance.

## Fixed-center picture drawing fixtures

The generated SVG and text drawings in `tests/fixtures/picture-render/` are
Copyright © 2026 Werner Stein, created with AI assistance (Codex, OpenAI),
and licensed under CC-BY-SA-4.0. See that directory's `README.md` for the
license link, attribution, sharing and adaptation notice. The renderer,
generator and tests remain AGPL-3.0-or-later.
