# Repository map

```text
crates/
  xvarna-types/       Stable IDs, result states, and ABI version definitions
  xvarna-geometry/    Canonical geometry primitives and reference algorithms
  xvarna-io/          OBJ import/export and mesh conversion reports
  xvarna-scene/       Immutable BLAS/TLAS scene and backend-neutral ray executor
  xvarna-cache/       Checksummed bounded memory/disk LRU cache with recovery
  xvarna-vayu/        Portable wgpu/WGSL compute backend with explicit CPU fallback
  xvarna-zurvan/      EPW weather parsing, schedules, and NREL SPA solar positions
  xvarna-hvare/       Sky view, annual irradiance, daylight, and Radiance runner
  xvarna-daena/       Isovist, intervisibility, corridors, view paths, and solar envelopes
  xvarna-study/       Pareto ranking, optimization, Parquet/glTF/HTML reporting, evidence records
  xvarna-ffi/         C ABI exported as xvarna_core
  xvarna-cli/         Standalone CLI for headless analysis and benchmarks
dotnet/
  Xvarna.Native/      Managed loader, safe native handles, and ABI checks
  Xvarna.Grasshopper/ Rhino 8 (net8.0) and Rhino 9 (net10.0) Grasshopper 1 connector
  Xvarna.Grasshopper2/ Independent Rhino 9 (net10.0) Grasshopper 2 connector
  Xvarna.Tests/       Managed contract tests (net8.0 and net10.0)
eng/                  Build, test, benchmark, and packaging scripts
docs/                 ADRs, architecture notes, SDK guides, tutorials, and validation specs
```

Dependencies always point one way: host connector → C ABI → Rust core. Analysis crates (`xvarna-daena`, `xvarna-hvare`) depend on the backend-neutral executor in `xvarna-scene`; `xvarna-vayu` implements it without leaking `wgpu` into callers. Core crates never reference RhinoCommon, Grasshopper, or UI state.
