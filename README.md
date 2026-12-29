# XVARNA

Environmental and spatial analysis engine for computational design. The core library is written in Rust (`edition = 2024`, MSRV `1.96.0`) and exposed via a C ABI, a standalone CLI, and thin .NET connectors for Rhino 8/9 and Grasshopper 1/2.

![Analytical Radiance sky and ground-reflection check](publication/evidence.png)

In the retained [Radiance 6.0.2 check](publication/README.md), the runner returns 9,998.81 lux under a 10,000-lux uniform sky and 4,999.41 lux of ground-reflected light against a 5,000-lux large-plane analytical reference.

## What it does

- **Mesh validation & repair (`xvarna-io`, `xvarna-geometry`):** Detects invalid indices, NaN/infinite coordinates, degenerate and duplicate faces, isolated vertices, naked/non-manifold edges, winding conflicts, and disconnected components, with BLAKE3 content hashing. Conservative repair removes bad faces and unused vertices without welding vertices or altering topology.
- **Immutable scenes & ray tracing (`xvarna-scene`, `xvarna-cache`):** Double-precision BLAS/TLAS snapshots with resource deduplication, static/dynamic delta updates, origin rebasing for large-world coordinates, and checksummed memory/disk LRU caching.
- **Portable GPU execution (`xvarna-vayu`):** Optional `wgpu`/WGSL traversal over shared BLAS/TLAS data. CPU `f64` remains the canonical reference; `Auto` mode reports fallback explicitly and `GPU` mode fails instead of falling back silently.
- **Weather & solar geometry (`xvarna-zurvan`):** EPW/WEA/CSV weather parsing, interval-centered UTC schedules, and Reda–Andreas NREL SPA solar positions validated against the published NREL example (`±0.0003°`).
- **Sky, irradiance & daylight (`xvarna-hvare`):** Fibonacci-sampled Sky View Factor and shadow masks, Perez 1990 tilted-surface annual irradiance (144 sky patches, 24 horizon sectors), fast direct/diffuse daylight matrices, annual sDA/ASE/UDI metrics, and an external Radiance runner (`oconv`/`rtrace` and `rfluxmtx`/`gendaymtx`/`dctimestep`).
- **Spatial visibility & solar envelopes (`xvarna-daena`):** 2D/3D isovists, intervisibility, visibility graphs (harmonic closeness, Brandes betweenness), target-view solid angles, view corridors/paths, material-aware solar scenarios, and screening solar envelopes.
- **Studies, optimization & reporting (`xvarna-study`):** Checkpointed ask/tell mixed-variable optimization, constraint-aware Pareto ranking, Saltelli/Jansen and Morris sensitivity designs, multi-fidelity discrepancy modeling, and self-contained JSON, Parquet, glTF 2.0, and HTML reports.

## Host compatibility

| Host | Target | Notes |
|---|---|---|
| Rhino 8.20+ / Grasshopper 1 | `net8.0` | Implemented and runtime-tested |
| Rhino 9 / Grasshopper 1 | `net10.0` | Implemented and runtime-tested against WIP SDK |
| Rhino 9 / Grasshopper 2 | `net10.0` | Separate connector (`Xvarna.Grasshopper2`), 49/49 capabilities; prerelease SDK pin, interactive canvas review pending |
| Native core | Rust `1.96.0` | `x86_64-pc-windows-msvc` for release builds; GNU target supported locally |

Current version: `0.19.0` (release candidate `1.0.0-rc.1`).

## Repository layout

```text
crates/     Rust core, domain engines, C ABI (xvarna-ffi), and CLI (xvarna-cli)
dotnet/     .NET native wrapper, GH1/GH2 connectors, and contract tests
docs/       Architecture specs, ADRs, SDK guides, tutorials, and validation contracts
eng/        Build, verification, benchmark, and packaging scripts
examples/   Grasshopper 1/2 example documents
validation/ Analytic test meshes and corpora
```

See [docs/architecture/repository-map.md](docs/architecture/repository-map.md) and [docs/architecture/compatibility-matrix.md](docs/architecture/compatibility-matrix.md) for module boundaries.

## Building and testing

On Windows PowerShell:

```powershell
./eng/bootstrap.ps1
./eng/check.ps1
```

Or run components directly:

```powershell
python tools/check_icons.py
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace

dotnet restore Xvarna.sln
dotnet build Xvarna.sln --configuration Release --no-restore
dotnet test dotnet/Xvarna.Tests/Xvarna.Tests.csproj --configuration Release --no-build
```

Packaging (requires Rhino 8 and/or Rhino 9 SDKs for host packages):

```powershell
./eng/package.ps1 -Configuration Release
./eng/install-local.ps1 -RhinoVersion 8
./eng/install-local.ps1 -RhinoVersion 9
```

Key outputs land under `artifacts/native/win-x64/xvarna_core.dll`, `artifacts/cli/win-x64/xvarna.exe`, and `artifacts/packages/`.

## Documentation

- [Master specification](docs/architecture/master-spec.md)
- [CLI reference](docs/cli.md)
- [.NET SDK guide](docs/sdk.md)
- [Rhino installation](docs/installation-rhino.md)
- [Tutorials](docs/tutorials/README.md)
- [Component icons](assets/icons/README.md)
- [Radiance acceptance run](docs/validation/radiance-executed.md)
- [Validation contracts](docs/validation/)

## Known boundaries

- Fast daylight omits multi-bounce interreflection and is not an LM-83 certification workflow; use the Radiance runner when interreflection matters.
- Solar envelope and PV potential calculations are early-massing screening proxies, not zoning compliance or bankable yield models.
- Automated GPU checks cover NVIDIA and Intel Vulkan adapters; AMD testing, long-duration soak runs, code signing, and interactive GH2 canvas acceptance remain open before a final `1.0.0` release.
- Direct weather/timestamp code uses `jiff` (`1.1.1`); `chrono` (`0.4.46`, `RUSTSEC-2026-0543` unmaintained) remains only as a transitive dependency of `arrow-array` (`60.3.0`).

## Contributing & license

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Licensed under Apache-2.0; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
