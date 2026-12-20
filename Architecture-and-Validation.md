# ITME — Architecture, Modules & Validation

**Version**: `2.3.0`  
**Repository**: `crvscience-itme`

## Source Modules (`src/`)
- `src/console.rs`
- `src/criticality.rs`
- `src/engine.rs`
- `src/geometry.rs`
- `src/gui.rs`
- `src/lib.rs`
- `src/macroevo.rs`
- `src/main.rs`
- `src/model.rs`
- `src/organisms.rs`
- `src/phylogeny.rs`
- `src/regimes.rs`
- `src/selection.rs`
- `src/spatial.rs`
- `src/thermo.rs`

## Test Suites (`tests/`)
- `tests/headless_and_geometry.rs`
- `tests/headless_validation.rs`
- `tests/regime_verification.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/itme-planetary-biosphere-evolution.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
