# EffectLibraryRust

Rust library and CLI for loading and saving Nintendo Switch VFX effect files (`.eff`, `.ptcl`). Decompiles `.eff` archives into editable JSON/text assets and re-encodes them with byte-for-byte parity against the reference C# exporter.

**Crates.io:** [`effect_library`](https://crates.io/crates/effect_library) **`1.1.1`**

## What's new in 1.1.1

1.1.1 is about containers the **game** accepts, not just containers that parse. A file can round-trip perfectly in software and still draw nothing on hardware, because the runtime relocates pointers using a table the writer has to get exactly right. Both the BFRES and BNSH writers had defects of that shape, and structural round-trip tests could not see either one.

**BFRES: the container is now the game's own layout.** Measured against the 296 BFRES pools in an extracted `effect/` tree: 1 of 296 reproduced byte-exactly before, 295 do now (the one exception is an editor-written preview file, not game data), and the relocation set matches on 292.

The defect that mattered was the relocation table. The writer marked four words of header padding as pointers and left five real pointers unrebased — so the game rewrote padding and followed addresses it never fixed up. Header, model, FVTX, FMAT, FSHP and FSKL runs all had to stop straddling their padding words and extend to their trailing reserved slot. Alongside that: no synthesised `ShaderAssign` block for materials whose pointer was null, a private 72-byte block per vertex buffer, the source's buffer-info word echoed instead of hardcoded, the string count field holding one *less* than the number of strings, `_RLT` written immediately after the buffer section rather than padded to 256, models interleaved header/block instead of all-headers-then-all-blocks, and single-model exports carrying their source header and dict key through so a merge reproduces the container its models came from.

**BNSH: the relocation table is derived, not hand-placed.** It is now built from the set of positions the writer actually wrote a file offset to. The previous table listed slots holding no offset; at load the runtime adds the image base to every listed slot, so each of those became a pointer to the base address and the game hung walking the container.

**Fidelity tests you can run against your own dump.** `crate/tests/bfres_corpus_fidelity.rs` compares body bytes, the GPU region through a merge, and relocation sets across a whole `effect/` tree. Three containers still relocate a different slot set; they are listed explicitly in the test so the gap cannot silently grow.

**New public API.** `bfres::export_single_model_with_session` (reuses one parse across many exports), `bfres::merge_model_files`, and `bntx::build_single_texture_bntx_public` — slice one texture out of a pool as its own BNTX without going through the filesystem. `PrimitiveInfo::preserve_binary_data` writes a primitive pool back verbatim instead of canonicalizing it; it exists for containers this crate does not model fully, and is off by default because canonicalizing is what reproduces the game's own layout.

## Build

From the repo root:

```bash
cargo build --release --bin effect_converter
```

The binary is written to `target/release/effect_converter`.

## CLI usage

Decompile an effect archive to a folder:

```bash
./target/release/effect_converter dump /path/to/ef_mario.eff /path/to/output
```

Recompile a decompiled folder back to `.eff`:

```bash
./target/release/effect_converter build /path/to/output/ef_mario /path/to/ef_mario_NEW.eff
```

Or install the `effect_library` crate from crates.io (binary name: `effect_converter`):

```bash
cargo install effect_library
effect_converter dump /path/to/ef_mario.eff /path/to/output
effect_converter build /path/to/output/ef_mario /path/to/ef_mario_NEW.eff
```

Header-only effects (no `Base.ptcl`) skip build, matching C# behavior.

## Using as a Rust crate

Add a dependency from [crates.io](https://crates.io/crates/effect_library):

```toml
[dependencies]
effect_library = "1.1.1"
```

Or use a path/git checkout when working on this repo:

```toml
[dependencies]
effect_library = { path = "crate" }
# effect_library = { git = "https://github.com/Common-Leap/EffectLibraryRust" }
```

### Load and dump an `.eff` file

```rust
use effect_library::{Dumper, NamcoEffectFile};
use std::fs;

let data = fs::read("ef_mario.eff")?;
let namco = NamcoEffectFile::load(&data)?;

Dumper::dump_namco(&namco, "output/ef_mario")?;
```

### Rebuild from a decompiled folder

```rust
use effect_library::Creator;
use std::fs;

let namco = Creator::create_namco_from_folder("output/ef_mario")?
    .expect("effect has Base.ptcl");
fs::write("ef_mario_NEW.eff", namco.save()?)?;
```

`Creator::create_ptcl_from_folder` rebuilds only the embedded PTCL when you do not need the EFFN wrapper.

### Work with PTCL directly

```rust
use effect_library::PtclFile;
use std::fs;

let bytes = fs::read("Base.ptcl")?;
let ptcl = PtclFile::load(&bytes)?;
let roundtrip = ptcl.save();
```

### Export embedded BFRES / BNTX / BNSH assets

```rust
use effect_library::bfres::{export_single_model, ResFile};
use effect_library::bntx;
use effect_library::bnsh;

let source = namco.ptcl_file.as_ref().unwrap()
    .primitive_info.as_ref().unwrap()
    .binary_data.as_ref().unwrap();
let bfres_bytes = export_single_model(source, model_index)?;
let normalized = ResFile::canonicalize(&bfres_bytes)?;
let reordered = bntx::reorder_and_save(&bntx_bytes, &texture_names)?;
let bnsh_bytes = bnsh::canonicalize(&shader_bytes)?;
```

## Verification

Scripts under `crate/scripts/` download/build reference tools and locate local game `.eff` files automatically. Game assets are not redistributable; setup symlinks `References/effect/` from a known export path or `$EFFECT_REFERENCE_PATH`.

```bash
cd crate
python3 scripts/compare_setup.py --all          # optional: prefetch tools + effect symlink
python3 scripts/batch_eff_roundtrip.py          # C# dump → C# vs Rust rebuild (328 effects)
python3 scripts/batch_eff_compare.py            # C# vs local dump accuracy
python3 scripts/compare_published_vs_optimized.py  # crates.io 1.0.0 vs local
python3 scripts/speedtest_csharp_rust.py        # dump-only timing
python3 scripts/speedtest_roundtrip.py --csharp # dump + build timing
```

Temp output goes under `References/tmp/` and is removed when each script finishes.

Integration tests in `creator.rs` optionally use folders under `/tmp/` when present; they skip otherwise.

### Corpus fidelity (BFRES)

The writer is calibrated against real game containers rather than against itself. Point `EFFECT_LIBRARY_EFF_CORPUS` at an extracted `effect/` tree:

```bash
EFFECT_LIBRARY_EFF_CORPUS=/path/to/export/effect cargo test --test bfres_corpus_fidelity
```

Three checks run: the body bytes of every pool, the GPU region after a single-model export and merge, and the `_RLT` relocation set. Without the variable they skip.

The relocation check is the one that catches faults nothing else can — a container with a wrong table parses correctly in every reader and still draws nothing on hardware. Read the table's section count at `_RLT + 8`; reading it from the wrong offset compares two empty sets and reports a perfect match, which is exactly how an earlier version of this test passed while the writer was broken.

Set `EFFECT_LIBRARY_TRACE_SECTIONS=1` to have the BFRES writer print each section as it is emitted, for locating where a mismatch starts.

## Credits

- [EffectLibrary](https://github.com/KillzXGaming/EffectLibrary) — reference implementation this port is based on
- [Joob's EffectLibrary fork](https://github.com/joobert/EffectLibrary) — C# EffectConverter used for parity testing (and some crash fixes from the original C# version)
- [eff_lib](https://github.com/ultimate-research/eff_lib/tree/main) — original project

## Publishing (maintainers)

From the repo root, after `cargo login`:

```bash
cargo publish -p effect_library
```
