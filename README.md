# EffectLibraryRust

Rust library and CLI for loading and saving Nintendo Switch VFX effect files (`.eff`, `.ptcl`). Decompiles `.eff` archives into editable JSON/text assets and re-encodes them with byte-for-byte parity against the reference C# exporter.

**Crates.io:** [`effect_library`](https://crates.io/crates/effect_library) **`1.1.1`**

## What's new in 1.1.1

Rewritten effect assets are now accepted by the game's own loader, not merely re-readable by other tools. A container can round-trip perfectly in software and still draw nothing on hardware, because the runtime rebases pointers through a relocation table that has to be exactly right. 1.1.1 makes both the BFRES and BNSH writers reproduce that table.

**BFRES output matches the game's layout.** Across the 296 BFRES pools in an extracted `effect/` tree, 295 are reproduced byte-exactly and 292 have an identical relocation set. The one non-matching pool is an editor-written preview file rather than game data. In practice this means models you export, merge, and write back keep rendering in-game.

**BNSH relocation tables are derived from the file itself.** Each entry is taken from a position the writer actually stored a file offset at, so the runtime never rebases a slot that does not hold a pointer.

**Dump and rebuild keeps more of the emitter.** `DepthMode`, `PassInfo`, `UnknownV36` and `Namev40` are now written to `EmitterData.json` and read back, so rebuilding no longer replaces them with empty strings and zero floats. The emitter combiner is also reconstructed against the file's vfx version rather than inferred from the JSON alone, which previously produced the wrong variant and dropped the combiner from the rebuilt emitter. Both affect effects at version 36 and above; the dump of a version 22 effect, which is what Super Smash Bros. Ultimate ships, is byte-for-byte what it was before.

**Fidelity checks you can run on your own dump.** `crate/tests/bfres_corpus_fidelity.rs` compares body bytes, the GPU region through an export-and-merge cycle, and relocation sets across an entire `effect/` tree. Three containers are known to relocate a different slot set and are listed explicitly in the test, so any new gap is visible.

**New public API:**

- `bfres::export_single_model_with_session` — reuse one parse across many exports.
- `bfres::merge_model_files` — combine models from several containers into one.
- `bntx::build_single_texture_bntx_public` — slice one texture out of a pool as its own BNTX, in memory.
- `PrimitiveInfo::preserve_binary_data` — write a primitive pool back verbatim instead of canonicalizing it. Off by default; canonicalizing is what reproduces the game's layout, so reach for this only when a container uses features this crate does not model.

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
python3 scripts/batch_eff_roundtrip.py          # C# dump → C# vs Rust rebuild, every effect found
python3 scripts/batch_eff_compare.py            # C# vs local dump accuracy
python3 scripts/compare_published_vs_optimized.py  # published crates.io baseline vs local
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

The relocation check catches faults nothing else can: a container with a wrong table parses correctly in every reader and still draws nothing on hardware. If you extend this check, read the table's section count from `_RLT + 8` — reading it from any other offset compares two empty sets and reports a perfect match regardless of what the writer produced.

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
