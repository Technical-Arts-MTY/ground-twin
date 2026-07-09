# Ground Twin

A field digital twin of terrain: a portable ecological instrument that couples a
soil-carbon model with on-device inference on edge hardware.

Ground Twin belongs to the **Natural Systems** work line of
[Technical Arts MTY](https://github.com/Technical-Arts-MTY).

## What it does

The instrument senses soil parameters in the field, feeds them into a
physics-based soil-carbon model, and runs inference locally on edge hardware so
the twin stays synchronized with the terrain it replicates — predicting change,
correcting in real time, and producing actionable results.

## Status

Skeleton. The structure is in place; the implementation is being built in the
open. See `docs/` for design notes and `PROGRESS.md` for the work log.

## Structure

```
ground-twin/
├── src/         model, sensing, and inference code
├── data/        measurements and datasets (raw / processed)
├── notebooks/   exploration and validation
├── hardware/    sensor and edge-device notes, schematics
└── docs/        design notes and references
```

## Getting started

```bash
gh repo clone Technical-Arts-MTY/ground-twin
cd ground-twin
python -m venv .venv && .venv/Scripts/activate   # Windows
pip install -r requirements.txt
```

## Contributing

Contributions are welcome. See the organization's
[contributing guide](https://github.com/Technical-Arts-MTY/.github/blob/main/CONTRIBUTING.md)
and [code of conduct](https://github.com/Technical-Arts-MTY/.github/blob/main/CODE_OF_CONDUCT.md).

## License

MIT. See `LICENSE`.
