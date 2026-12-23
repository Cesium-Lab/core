# Core

Domain-independent mathematics, numerics, general physics, and constants shared by
the other Cesium Lab repositories.

Has `core` as a dependency.

```
python/src/cesium/core/
  constants.py        unit conversions and physical constants
  math/               base vectors, rotations, quaternions, stats, integrators
  physics/            energy, rigid-body dynamics
docs/math/            theory notes
```

```sh
python -m pip install -e "./core/python[dev]"
python -m pytest core/python
```
