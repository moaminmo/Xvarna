# Radiance acceptance example

![Radiance sky and ground-reflection check](evidence.png)

Runs the production Radiance exporter and runner against two analytical checks using Radiance 6.0.2:

- Uniform 10,000-lux sky: 9,998.81 lux
- Ground-reflected light (large Lambertian plane, 5,000-lux reference): 4,999.41 lux

## Reproduce

Requires a local Radiance installation:

```powershell
$env:RAYPATH = 'C:/Radiance/lib'
cargo run -p xvarna-hvare --example radiance_acceptance --locked -- 'C:/Radiance/bin' publication/radiance.csv
```

Raw output is stored in [radiance.csv](radiance.csv). To re-render the chart from the retained CSV:

```powershell
python -m pip install -r publication/requirements.txt
python publication/render_figure.py
```

## Files

- [radiance.csv](radiance.csv) — recorded fixture output (Windows x64, 2026-09-19)
- [render_figure.py](render_figure.py) — matplotlib generator for `evidence.png` and `evidence.svg`
- [manifest.json](manifest.json) — SHA-256 checksums for the fixture inputs, output, and figures
- [../crates/xvarna-hvare/examples/radiance_acceptance.rs](../crates/xvarna-hvare/examples/radiance_acceptance.rs) — example runner

This verifies the analytical sky/ground fixture only; it is not a measured-building validation.
