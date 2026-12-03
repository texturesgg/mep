# MEP-1: Melee Asset Packs & Cosmetic Safety

- **Status:** Draft v0 (2026-12-02, synced to reference implementation; open for review)
- **Scope:** Portable Melee asset pack manifest (`pack.json`), fail-closed cosmetic-safety classification (Tier A + Tier B), and clean-room offline gameplay fingerprints (`.mep1` bundle format).

## 1. Problem

Melee visual assets (character skins, custom stages, effect recolors, HUD/menu themes, CSPs) are currently distributed as loose `.dat` files, ISO patches, or launcher-specific folders with no shared manifest and no verifiable proof that a file is safe for online play.

A single Melee `.dat` mixes rendering data (meshes, materials, textures, palettes, material animations) with simulation data (bone rest transforms, joint flags, constraints/IK, hitboxes, stage collision, spawn points, blast zones, particle scripts that consume `HSD_Rand`). Loading an unverified `.dat` in netplay causes silent desyncs or unfair gameplay changes.

`MEP-1` defines three clean-room primitives:
1. A portable **Asset Pack Manifest** (`pack.json`) supporting whole-file overrides and surgical patches across PC ports, emulators, and Wii.
2. A deterministic, **fail-closed Cosmetic Safety** specification proving whether a modified `.dat` can affect simulation relative to a clean NTSC 1.02 base file.
3. A **Clean-Room Offline Fingerprint Format** (`.mep1` bundle) storing one-way SHA-256 gameplay digests (zero copyrighted bytes) so browsers, catalogs, bots, and launchers can run the exact same verification without possessing a game disc.

## 2. Design Principles

- **Client-agnostic:** No client-, emulator-, or catalog-specific keys or namespaces.
- **BYOD / clean-room:** Specs, fingerprint bundles, and conformance test vectors contain zero copyrighted game bytes. Patch-mode packs distribute diffs only.
- **Fail-closed safety:** Anything the classifier cannot parse, recognize, or prove display-only MUST be classified `gameplay`, never `cosmetic`.
- **Safety vs. hardware budget are separate:** A high-poly HD skin that preserves the exact vanilla skeleton is `cosmetic` (desync-safe on PC), even if it exceeds GameCube/Wii MEM1 limits. Hardware budgets are declared and checked orthogonally.
- **Receivers own trust:** Hosts MUST verify pack entries locally against the user's own clean NTSC 1.02 base or a trusted `.mep1` fingerprint bundle before allowing them in online play. `pack.json` intentionally omits any self-declared safety class so hosts cannot accidentally skip verification.

## 3. Asset Pack Manifest (`pack.json`)

`MEP-1` packs target **NTSC 1.02 Melee (`GALE01` rev 2)**. A pack is a directory or `.zip` archive containing `pack.json` at its root:

```json
{
  "schema": "mep.asset-pack/1",
  "id": "author.crimson-fox",
  "version": "1.0.0",
  "name": "Crimson Fox",
  "authors": ["ExampleAuthor"],
  "entries": [
    {
      "disc_path": "/PlFxNr.dat",
      "mode": "replace",
      "file": "files/PlFxNr.dat"
    }
  ],
  "previews": {
    "csp": "previews/csp.webp"
  }
}
```

Required fields:
- Top-level: `schema` (`"mep.asset-pack/1"`), `id` (lowercase ASCII `[a-z0-9._-]`, starting with alphanumeric, max 128 bytes, no `..`), `version` (SemVer), `name` (non-empty), `authors` (non-empty list of non-empty strings), `entries` (non-empty).
- Per entry: `disc_path` (must start with `/`; case-insensitive duplicates MUST be rejected), `mode` (`"replace"` or `"patch"`), `file`; plus `base_sha256` (64 lowercase hex chars) when `mode == "patch"`.

Optional fields:
- Top-level: `need` (list of capability keys), `previews` (map of non-empty role → relative image path, e.g. `"csp"`, `"stock"`, `"thumb_wii"`).
- Per entry: `sha256` (64 lowercase hex chars; if present, readers MUST verify it before loading).

Path & pack-level rules:
- Every `entries[*].file` and `previews[*]` path MUST be a safe relative POSIX path (no leading `/`, no `\`, no `.` or `..` segments, no `:`, no NUL).
- A pack is cosmetic-safe only if `"gameplay-override"` is absent from `need` and every entry verifies as `cosmetic`.

### 3.1 Entry Modes

| Mode | Payload | When to use |
| --- | --- | --- |
| `replace` | Full `.dat` / `.usd` file | Existing ecosystem compatibility (whole costume/stage DATs). |
| `patch` | Single RFC 8878 Zstandard (`.zst`) frame compressed with the vanilla base file (`base_sha256`) as a raw-content prefix dictionary (Section 3.2) | Clean-room distribution without redistributing unchanged base bytes; tiny downloads; bit-exact reconstruction. |

### 3.2 Patch Entry Format (`mode == "patch"`)

A `patch` entry's payload (`file`, recommended suffix `.zst`) MUST be a single **RFC 8878 Zstandard frame** compressed using the unmodified NTSC 1.02 vanilla base file (`base_sha256`) as a **raw-content prefix dictionary** (`ZSTD_CCtx_refPrefix` / `ZSTD_DCtx_refPrefix`, identical to `zstd --patch-from=<vanilla> <modded> -o <patch.zst>`).

Encoders SHOULD set `Content_Checksum_Flag = 1`, emit `Frame_Content_Size`, and size `windowLog` to cover `base.len()` (up to `windowLog = 24`).

Decoders MUST enforce all of the following rules and fail closed on any violation:
1. **Verify base first:** Read the user's clean NTSC 1.02 base file for `disc_path` and verify `SHA256(base) == base_sha256`.
2. **Verify patch checksum (if declared):** If `entry.sha256` is present, verify `SHA256(file) == entry.sha256` before decoding.
3. **Single standard Zstd frame:** Payload MUST start with Zstandard frame magic `28 B5 2F FD`, MUST have `Dictionary_ID_Flag == 0` (raw prefix dictionary, not a formatted dictionary ID), and MUST NOT contain concatenated frames, skippable frames, or trailing bytes after the frame ends.
4. **Hard memory bounds:** Reject any frame whose window size exceeds `2^24` bytes (**16 MiB**, `windowLog <= 24`) or whose `Frame_Content_Size` (or streamed output) exceeds **64 MiB**.
5. **Verify reconstructed output:** Run Section 4 cosmetic-safety verification on `(base, reconstructed_bytes)`.

An offline verifier that only possesses a `.mep1` fingerprint bundle (and no vanilla base bytes) cannot reconstruct `mode == "patch"` entries and MUST fail closed rather than assuming a patch is cosmetic.

### 3.3 Capability Keys (`need`)

Unknown keys in `need` MUST cause a host to refuse the pack (fail closed):
- `gameplay-override`: pack intentionally modifies simulation data (never allowed in cosmetics-only queues).
- `extended-slots`: targets non-vanilla slot indices (e.g., expanded costume or stage slots).
- `hd-textures`: contains texture dimensions exceeding GameCube/Wii GX limits (`> 1024x1024` or non-GX formats) for PC hosts only.

## 4. Formal Cosmetic Safety Specification

Given a vanilla NTSC 1.02 archive `V` (or its Section 5 fingerprint) and a candidate archive `M` for the same disc path, the classifier outputs one of:
- `cosmetic`: mathematically proven that every difference between `V` and `M` lies strictly inside display-only structures never read by the simulation.
- `gameplay(reason, path)`: a concrete simulation-bearing difference or unparseable/unrecognized structure was found, with a short reason and optional root/joint path.
- `not_applicable`: `V` is not applicable to the requested tier (e.g., passing a stage archive to Tier A, or an unrecognized file stem in a bundle lookup).

All bounds checks, relocation validation, and cycle/depth caps MUST run before or during traversal. Any out-of-bounds offset, unrelocated non-zero pointer, overlapping relocation/extern site, repeated extern site, unterminated string, or chain exceeding its step cap yields `gameplay`.

### 4.1 Tier A: Fighter Costumes (`PlXx*.dat`, Schema-Free HSD Proof)

A Tier A costume archive has **zero externs**, at least one `*_joint` root, and public roots consisting **exclusively** of `*_joint` and `*_matanim_joint` symbols. Verification needs no game-specific struct table:

1. **Roots and externs:** `M` MUST have zero externs and the exact same sorted list of public root names as `V`.
2. **MatAnim roots (`*_matanim_joint`):** Ignored (display-only).
3. **Joint tree bijection (`*_joint`):** Push paired `(v_off, m_off)` for every `*_joint` root in sorted root-name order onto a LIFO stack and walk depth-first, maintaining a two-way pointer bijection (`pairs` and `reverse`). Any topology or pointer-aliasing mismatch fails with `skeleton`.
4. **Per-joint invariants (`HSD_Joint`, `0x40` bytes):**
   - `flags` (`+0x04`, `u32` big-endian):
     - Display-only bitmask:
       ```text
       RENDER_FLAGS = 0b111 | (1 << 7) | (1 << 8) | (1 << 16) | (7 << 18) | (7 << 28)
                    = 0x701D_0187
       ```
       (skinning/skeleton/envelope mode, lighting, texgen, specular, render-pass bits) MAY differ.
     - `JOBJ_CLASSICAL_SCALE` (`1 << 3 = 0x0000_0008`) MAY differ on a **non-root** joint whose rest scale (`+0x20..+0x2C`) is byte-identical to `(1.0f, 1.0f, 1.0f)` (`3F 80 00 00 3F 80 00 00 3F 80 00 00`). Root joints are excluded because the game scales fighters at the root.
     - `JOBJ_PTCL` (`1 << 5`) and `JOBJ_SPLINE` (`1 << 14`) MUST be clear (otherwise fail closed: `layout (a spline or particle joint)`).
     - All remaining flag bits MUST match identically (`joint flags`).
   - Rest transform (`+0x14..+0x38`, `0x24` bytes: rotation `xyz`, scale `xyz`, translation `xyz`): MUST match byte-for-byte (including IEEE-754 float bit patterns; otherwise `joint transforms`).
   - `inverse_bind` (`+0x38`): MUST be null (`0`) or a valid relocated in-bounds pointer; target bytes ignored.
   - `class_name` (`+0x00`): both null or valid relocated pointers to identical NUL-terminated byte strings (`joint classes`).
   - `u.dobj` (`+0x10`): MUST be null (`0`) or a valid relocated in-bounds pointer; target subtree ignored.
   - `child` (`+0x08`) and `next` (`+0x0C`): both null or both valid relocated pointers; non-null pairs pushed onto the stack in order `child` then `next` (`skeleton`).
   - `robj` (`+0x3C`): walk paired `HSD_RObjDesc` chains (`0x0C` bytes per node, max **4,096** steps). Node `flags` (`+0x04`) MUST match identically (`reference objects`). Dispatch on `flags & 0x7000_0000`:
     - `REFTYPE_JOBJ` (`0x1000_0000`): `+0x08` MUST be a non-null relocated pointer on both sides; push paired joint targets onto the joint stack.
     - `REFTYPE_LIMIT` (`0x2000_0000`): raw word at `+0x08` MUST match identically.
     - `REFTYPE_IKHINT` (`0x4000_0000`): `+0x08` MUST be a non-null relocated pointer on both sides; 8-byte target payload MUST match byte-for-byte.
     - Any other type (e.g. `REFTYPE_EXP`) fails closed (`layout (an expression reference object)`).

### 4.2 Tier B: General Archives — Stages, Effects, HUD, Menus (`Gr*.dat`, `Ef*.dat`, `Mn*.dat`, `If*.dat`)

Tier B archives interleave simulation objects (`coll_data`, spawns, blast zones, moving platforms, particle scripts that consume `HSD_Rand`) with models and textures. Verification uses a deterministic, clean-room static classification table (zero DWARF or game binaries required):

1. **Externs and roots:**
   - Walk every extern fixup chain (`site -> word(site) -> ... -> 0xFFFF_FFFF`). Any out-of-bounds site, overlap with a relocation site, or repeated extern site fails closed.
   - Sorted extern symbol multisets MUST match identically (`external symbols`).
   - Sorted public root name lists MUST match identically (`roots`).
2. **Draw-only roots (skipped completely):**
   - Suffixes: `_image`, `_tlut`, `_tlut_desc`, `_matanim_joint`, `_shapeanim_joint`, `_scene_lights`.
   - Exact name: `map_plit`.
3. **Static object classification pass (discovering `joints`, `draw_objects`, `tex_banks`, and `known_sizes`):**
   - Define `bounds = {all root offsets} ∪ {all relocation target offsets} ∪ {data.len()}`.
   - **`*_joint` root:** enqueue root offset into `joints`.
   - **`map_texg` root:** mark root offset in `tex_banks`.
   - **`*_scene_data` root (`SceneDesc`, `0x10` bytes):** `+0x00` → null-terminated `DynamicModelDesc**` list (max 4,096 entries); `+0x08` → `draw_objects`; `+0x0C` → `SceneFogDesc` (`0x08` bytes, `+0x00` → `draw_objects`).
   - **`*_scene_models` root** and exact HUD roots **`Stc_scemdls`, `Stc_rarwmdls`, `lupe`, `tdsce`**: null-terminated `DynamicModelDesc**` list (max 4,096 entries).
   - **`quake_model_set` root:** single `DynamicModelDesc` (`0x10` bytes).
     - Each `DynamicModelDesc` (`0x10` bytes): `+0x00` → `joints`; `+0x08` and `+0x0C` → `draw_objects`.
   - **`itemdata` root:** null-terminated `GroundItemData**` list (max 4,096 entries). Each `GroundItemData` (`0x08` bytes) has `+0x04` → `Article` (`0x18` bytes):
     - `Article+0x0C` → contiguous `0x10`-byte `ItemStateDesc` array up to next `bounds` entry (`+0x04` and `+0x08` of each entry → `draw_objects`).
     - `Article+0x10` → `ItemModelDesc` (`0x10` bytes, `+0x00` → `joints`).
   - **`eff*DataTable` root:** `+0x04` → `tex_banks`; embedded `0x14`-byte `EF_EffectDesc` entries from `+0x08` up to next `bounds` entry (`+0x04` → `joints`, `+0x0C` and `+0x10` → `draw_objects`).
   - **`map_head` root (`0x30` bytes):**
     - `+0x00`/`+0x04`: `general_points` table (`count * 0x0C` bytes; each entry `+0x00` → `joints`).
     - `+0x08`/`+0x0C`: `model_groups` table (`count * 0x34` bytes; each entry `+0x00` → `joints`; `+0x08`, `+0x0C`, `+0x18`, `+0x1C` → `draw_objects`).
     - `+0x18`/`+0x1C` (light overrides) and `+0x20`/`+0x24` (ground shadows): up to `min(count, avail, 4096)` 8-byte entries (`+0x00` → `draw_objects`).
     - `+0x28`/`+0x2C`: shadow-receiving `MObj**` list (up to `min(count, 4096)` pointers → `draw_objects`).
   - **Joint closure:** recursively follow relocated `child` (`+0x08`) and `next` (`+0x0C`) pointers from all discovered `joints` (marking each `0x40`-byte node in `joints`).
4. **Object length rule (`object_len(at)`):**
   - `0x40` if `at ∈ joints`;
   - explicit `known_sizes[at]` if recorded above;
   - otherwise `next_bound(at) - at` where `next_bound(at)` is the smallest entry in `bounds` strictly greater than `at` (or `data.len()`).
5. **Typed bijection walk:**
   - For each non-draw root in sorted root-name order, push `(v_off, m_off)` onto a LIFO stack and walk depth-first with a two-way pointer bijection across the archive:
     - **`tex_banks`:** compare group count `n <= 0x10000`; for each `g in 0..n`, group offset nullability MUST match, and for non-null groups (`ga = base + off`), the `0x18`-byte header MUST match byte-for-byte (`num = u32(0)`, `fmt = u32(4)`, `palnum = u16(0x14)`, `palflag = u16(0x16)`). Entry count is:
       ```text
       entries = num               if fmt not in 8..=10
               = num + 1           if (palflag & 1) != 0
               = num + palnum      if palnum != 0
               = num * 2           otherwise
       ```
       (`entries <= 0x10000`). Entry nullability for `0..entries` at `ga + 0x18 + e*4` MUST match; image and palette pixel payloads may differ freely.
     - **`draw_objects`:** skipped completely.
     - **`joints`:** `flags & !RENDER_FLAGS` MUST match identically (note: unlike Tier A, Tier B does not exempt `JOBJ_CLASSICAL_SCALE`). Skip `+0x04` (`flags`), skip `+0x38` (`inverse_bind`), and skip `+0x10` (`dobj`) when `flags & (JOBJ_PTCL | JOBJ_SPLINE) == 0`. Compare all remaining bytes, relocations, and externs via the general region rule below.
     - **General region comparison (`0..object_len`):** walk byte-by-byte, skipping skipped 4-byte fields:
       - If an extern site is present at `at + i`, both sides MUST have the same extern symbol name (`i += 4`).
       - Else if a relocation site is present at `at + i`, both sides MUST have a relocation site and their target pair is pushed onto the bijection stack (`i += 4`).
       - Else the raw byte MUST match identically (`i += 1`).

### 4.3 Hardware Budget Profile (Orthogonal to Cosmetic Safety)

Hosts targeting GameCube/Wii hardware (or competitive Slippi-on-Dolphin) MAY additionally evaluate a separate budget profile (uncompressed DAT size cap, triangle/vertex count, GX-native formats, 32-byte alignment, `PlXxAJ` compatibility). Budget results MUST remain separate from the `cosmetic` vs. `gameplay` verdict so PC hosts are not forced to reject desync-safe HD assets.

## 5. Clean-Room Offline Fingerprints & `.mep1` Bundle Format

To verify candidate `.dat` files without shipping copyrighted vanilla assets (for example in a web browser, upload validator, or Discord bot), `MEP-1` defines deterministic SHA-256 gameplay fingerprints and a compact binary container (`.mep1`).

All integers in hash streams and binary containers are **big-endian**. Define helper:
- `len_bytes(b) = u32_be(b.len()) || b`
- `str16(s) = u16_be(s.len()) || utf8(s)`
- `short_tag(b) = u16_be(SHA256(b)[0..2])`

### 5.1 Canonical Stem Normalization

Disc filenames normalize to a canonical lowercase stem:
1. Take the substring after the last `/` or `\`.
2. Strip everything from the first `.` onward.
3. Convert ASCII uppercase to lowercase.

Examples: `"/PlFxNr.dat"` → `"plfxnr"`, `"C:\\mods\\GrNBa.usd"` → `"grnba"`.

### 5.2 Tier A Canonical Costume Fingerprint (`MEP1-COSTUME-V1`)

1. `roots_hash = SHA256(u32_be(names.len()) || len_bytes(names[0]) || ...)` over all sorted public root names.
2. Assign canonical `u32` IDs (`0, 1, 2, ...`) on first sight (`intern(offset)`).
3. Initialize `master = SHA256("MEP1-COSTUME-V1\0" || roots_hash || u32_be(joint_roots.len()))`. For each `*_joint` root offset in sorted root-name order, emit `u32_be(intern(root_off))` to `master` and push `root_off` onto a LIFO stack.
4. Pop `a` from stack until empty:
   - `cid = intern(a)`.
   - If `a` was already visited, feed `0xFE || u32_be(cid)` into `master` and continue.
   - Validate joint `a` using Section 4.1 rules, computing `masked_flags`, `transform[36]`, optional `class_bytes`, `child_id`/`next_id` (`0xFFFF_FFFF` if null; non-null targets interned and pushed in order `child` then `next`), and `robj_digest`:
     - `robj_hasher` hashes each `RObj` node as `0x01 || u32_be(rf) || payload` where `payload` is `u32_be(intern(j))` (+ push `j`) for `REFTYPE_JOBJ`, `u32_be(word)` for `REFTYPE_LIMIT`, or `hint[8]` for `REFTYPE_IKHINT`, terminated by `0x00`.
   - Feed into `master`:
     ```text
     0x01 || u32_be(cid) || u32_be(masked_flags) || transform[36]
          || (0x01 || len_bytes(class_bytes)  OR  0x00)
          || u32_be(child_id) || u32_be(next_id) || robj_digest[32]
     ```
   - Record a 10-byte per-joint diagnostic `JointDigest`:
     - `flags_tag = short_tag(u32_be(masked_flags))`
     - `transform_tag = short_tag(transform[36])`
     - `class_tag = short_tag(0x01 || class_bytes)` if present else `short_tag([0x00])`
     - `skeleton_tag = short_tag(u32_be(child_id) || u32_be(next_id))`
     - `robj_tag = u16_be(robj_digest[0..2])`
5. `digest = master.finalize()`.

Verification computes the candidate's `CostumeFingerprint`: `roots_hash` mismatch → `gameplay("roots")`; `digest` match → `cosmetic`; otherwise compare `joints` in DFS order to report the first mismatching joint index and field (`joint flags`, `joint transforms`, `joint classes`, `skeleton`, `reference objects`).

### 5.3 Tier B Canonical Archive Fingerprint (`MEP1-ARCHIVE-V1`)

1. `externs_hash = SHA256(u32_be(exts.len()) || len_bytes(exts[0]) || ...)` over sorted extern symbol multiset.
2. `roots_hash = SHA256(u32_be(roots.len()) || len_bytes(roots[0].name) || ...)` over sorted public root names.
3. Initialize `master = SHA256("MEP1-ARCHIVE-V1\0" || externs_hash || roots_hash)`.
4. Maintain archive-wide `intern(offset) -> u32` (`0, 1, 2, ...`) and `visited` set. For each non-draw root `(root_name, root_off)` in sorted root-name order:
   - Initialize `rh = SHA256(len_bytes(root_name) || u32_be(intern(root_off)))`.
   - Push `root_off` onto a LIFO stack; pop `at` until empty:
     - `cid = intern(at)`.
     - If already visited: feed `0xFE || u32_be(cid)` into `rh` and continue.
     - Feed `u32_be(cid)` into `rh`.
     - If `at ∈ tex_banks`: feed `0x03 || u32_be(n)` and for each group either `0x00` (null) or `0x01 || hdr[0x18] || u32_be(entries) || (0x01 if entry != 0 else 0x00)*`.
     - Else if `at ∈ draw_objects`: feed `0x02`.
     - Else: feed `(0x01 if joint else 0x00) || u32_be(object_len(at))`, plus `u32_be(flags & !RENDER_FLAGS)` if `joint`. Walk `i` across `0..object_len(at)` skipping skipped 4-byte fields:
       - extern site → `0xE0 || len_bytes(sym)` (`i += 4`)
       - relocation site → `0xD0 || u32_be(intern(target))` and push `target` (`i += 4`)
       - raw byte → `0xB0 || byte` (`i += 1`)
   - `root_digest = rh.finalize()`; feed `len_bytes(root_name) || root_digest[32]` into `master` and record `(root_name, root_digest)`.
5. `digest = master.finalize()`.

### 5.4 `.mep1` Binary Bundle Container

A `.mep1` bundle stores deduplicated `GameplayFingerprint` records mapped from canonical disc stems:

```text
magic:       [u8; 4] = "MEP1" (4D 45 50 31)
version:     u8      = 1
fp_count:    u32_be
fingerprints: fp_count * FingerprintRecord
entry_count: u32_be
entries:     entry_count * (str16(canonical_stem), fp_index: u32_be)
```

Each `FingerprintRecord` begins with a 1-byte `kind`:
- `kind = 1` (Tier A Costume):
  ```text
  roots_hash:  [u8; 32]
  digest:      [u8; 32]
  joint_count: u16_be
  joints:      joint_count * (flags_tag: u16_be, transform_tag: u16_be,
                              class_tag: u16_be, skeleton_tag: u16_be,
                              robj_tag: u16_be)
  ```
- `kind = 2` (Tier B Archive):
  ```text
  externs_hash: [u8; 32]
  roots_hash:   [u8; 32]
  digest:       [u8; 32]
  root_count:   u16_be
  roots:        root_count * (str16(name), digest: [u8; 32])
  ```

Canonical serialization rules:
- `entries` are sorted lexicographically by `canonical_stem`, and `fingerprints` are compacted/ordered by first encounter in `entries` with unreferenced fingerprints pruned.
- Readers MUST reject bad magic, unsupported version, unknown `kind`, out-of-bounds `fp_index`, invalid UTF-8 strings, truncated input, or trailing bytes.

### 5.5 Filename-Independent Identification (`verify_by_roots`)

When a candidate `.dat` has been renamed by an author, a verifier MAY compute its sorted public `roots_hash` and look up matching fingerprints in the bundle. Identification MUST succeed **only** if every matching bundle entry points to the exact same `fp_index`; if two distinct gameplay baselines share identical root names, lookup MUST return unmatched (`None`) and fail closed.

## 6. Threat Model

- **Untrusted archives:** A hostile `.dat` may craft overlapping relocations, cyclic pointer graphs, huge symbol tables, or zip bombs. All parsers MUST enforce hard resource limits (max relocations, roots, externs, traversal depth, decompressed size) and reject malformed inputs before allocation.
- **Unverified packs:** A pack omitting `"need": ["gameplay-override"]` may still ship modified hitboxes or stage collision. Hosts MUST run local `MEP-1` verification against the user's clean disc image or a trusted `.mep1` bundle rather than assuming an unlisted pack is cosmetic.
- **No executable payloads:** `MEP-1` packs contain data only. Any archive containing relocatable code (e.g., `ftFunction`/`itFunction` symbols or Gecko codes) MUST fail cosmetic verification.

## 7. Clean-Room Conformance Test Vectors

The two synthetic archives below contain **zero copyrighted bytes**. Any compliant `MEP-1` implementation MUST produce the exact SHA-256 digests and 353-byte `.mep1` bundle shown.

### 7.1 Vector A — Synthetic Tier A Costume (`PlTest.dat`, 246 bytes)

Two joints (`Test_joint` root `0x00` with `flags = 0`, `scale = (1,1,1)` → child `0x40` with `flags = 0x10`, `scale = (1,1,1)`, `pos = (0, 2.0, 0)`, `dobj -> 0x80`), plus `Test_matanim_joint` (`0x90`):

```hex
000000f6000000a0000000020000000200000000000000000000000000000000
0000000000000000000000400000000000000000000000000000000000000000
3f8000003f8000003f8000000000000000000000000000000000000000000000
0000000000000010000000000000000000000080000000000000000000000000
3f8000003f8000003f8000000000000040000000000000000000000000000000
1111111111111111111111111111111122222222222222222222222222222222
00000008000000500000000000000000000000900000000b546573745f6a6f69
6e7400546573745f6d6174616e696d5f6a6f696e7400
```

Expected Tier A fingerprint:
- `roots_hash`: `18443e93ebba48ec09ff0b70bd9dfbec71f374a01c0aedfb2afebdb72605b91d`
- `digest`: `6218fcee57cb5aea862d551fd7eede9a787409f7c87cbd20e6501b37ee7e5836`
- `joints[0]`: `(flags=0xdf3f, transform=0x7b18, class=0x6e34, skeleton=0x1022, robj=0x6e34)`
- `joints[1]`: `(flags=0x5085, transform=0x71a0, class=0x6e34, skeleton=0x12a3, robj=0x6e34)`

### 7.2 Vector B — Synthetic Tier B Stage (`GrTest.dat`, 279 bytes)

Four roots: `coll_data` (16 bytes `0xAA`), `stage_image` (16 bytes `0x33`), `stage_joint` (`flags = 0x10`, `pos = (1.0, 0, 0)`, `dobj -> 16 bytes 0x44`), and `map_texg` (1 CMPR `8x8` group with 1 non-null entry pointing to 16 bytes `0x55`):

```hex
00000117000000a8000000010000000400000000000000000000000000000000
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa33333333333333333333333333333333
0000000000000010000000000000000000000060000000000000000000000000
3f8000003f8000003f8000003f80000000000000000000000000000000000000
444444444444444444444444444444440000000100000008000000010000000e
0000000800000008000000000000000000000020000000005555555555555555
5555555555555555000000300000000000000000000000100000000a00000020
000000160000007000000022636f6c6c5f646174610073746167655f696d6167
650073746167655f6a6f696e74006d61705f7465786700
```

Expected Tier B fingerprint:
- `externs_hash`: `df3f619804a92fdb4057192dc43dd748ea778adc52bc498ce80524c014b81119`
- `roots_hash`: `066a4752c0d36b99ae092675eb9d4101872f3830515d940a00efc3fa0b2fdf36`
- `digest`: `a9006e456fc9979ac3d9d536357bace62b4b9da2c0131c32e677319e38bacd62`
- `roots["coll_data"]`: `fb388abd9ba9c2a03d0c9f6bf4c06dd70530568b366a0409f52e33ffc08a022b`
- `roots["map_texg"]`: `d52249a8b7d377b875e0d79651208e42aa10f5991fd6c62935fb9dfbd15994bd`
- `roots["stage_joint"]`: `164382e5ab4c8a909778267294e83a31aa9e8ebba4980bc320d10be8bd4d645e`

### 7.3 Vector C — Combined `.mep1` Bundle (`grtest` + `pltest`, 353 bytes)

```hex
4d455031010000000202df3f619804a92fdb4057192dc43dd748ea778adc52bc
498ce80524c014b81119066a4752c0d36b99ae092675eb9d4101872f3830515d
940a00efc3fa0b2fdf36a9006e456fc9979ac3d9d536357bace62b4b9da2c013
1c32e677319e38bacd6200030009636f6c6c5f64617461fb388abd9ba9c2a03d
0c9f6bf4c06dd70530568b366a0409f52e33ffc08a022b00086d61705f746578
67d52249a8b7d377b875e0d79651208e42aa10f5991fd6c62935fb9dfbd15994
bd000b73746167655f6a6f696e74164382e5ab4c8a909778267294e83a31aa9e
8ebba4980bc320d10be8bd4d645e0118443e93ebba48ec09ff0b70bd9dfbec71
f374a01c0aedfb2afebdb72605b91d6218fcee57cb5aea862d551fd7eede9a78
7409f7c87cbd20e6501b37ee7e58360002df3f7b186e3410226e34508571a06e
3412a36e34000000020006677274657374000000000006706c74657374000000
01
```

### 7.4 Vector D — Clean-Room Zstd Patch (`PlTest.dat.zst`, 26 bytes)

Applies a cosmetic edit to Vector A (`PlTest.dat`, replacing the 16-byte `dobj` payload at file offset `0xA0..0xB0` from `0x11 * 16` to `0x99 * 16`) as a single RFC 8878 Zstd frame using Vector A as a raw-content prefix dictionary (`zstd --patch-from`):

- `base_sha256`: `b611d374e75e3fcd2bc93f95bae35f007d8357dc86e677d5e8c3f14101826375`
- `patch_sha256`: `7b402189527c82effe3ce9aa4bdfb05b1e2e74efd04cfdf83be1275622f1f55e`
- `output_sha256`: `4f003711de659147b28c757933a4d726b472261bf40e29f85a1d123b43fb0531`

```hex
28b52ffd24f66d0000089903000350c0bbebe429130479db89f2
```

Decoding with Vector A as raw prefix MUST yield 246 bytes matching `output_sha256` and classify as `cosmetic` (with the exact same Tier A fingerprint digest as Vector A).

## 8. Open Questions for Peer Review

1. **Zstd patch bounds (Section 3.2):** Does `windowLog <= 24` (16 MiB) fit comfortably on Wii/browser hosts, or should Wii-profile packs cap `windowLog` lower (e.g. `22` = 4 MiB)?
2. **Wii budget numbers:** Confirm exact per-slot file size, vertex/poly, and texture memory limits with Wii-targeting ports and veteran DAT tool maintainers.
3. **Preview asset roles:** Confirm standard roles (`csp`, `stock`, `thumb_wii` at `128x112` WebP) and fit mode (`cover` vs `scale-down`).
4. **Container extension:** Keep `.zip` (universal) vs define `.mep1.zip` or interoperate with `.ssbm` bundles?
5. **Tier B `JOBJ_CLASSICAL_SCALE`:** Confirm whether Tier B joints should mirror Tier A's `(1,1,1)`-scale non-root exemption or remain strict.
