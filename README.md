# Core

Domain-independent mathematics, numerics, general physics, and constants shared by
the other Cesium Lab repositories. `core` is a leaf: it never imports another
Cesium domain (gnc, sim, senses, ...).

## Python: `cesium-core` → `cesium.core`

```
python/src/cesium/core/
  constants.py        unit conversions and physical constants
  math/               base vectors, rotations, quaternions, stats, integrators
  physics/            energy, rigid-body dynamics
docs/math/            theory notes
```

`cesium` is a PEP 420 namespace package; there is no `cesium/__init__.py`.

```sh
python -m pip install -e "./core/python[dev]"
python -m pytest core/python
```

Migrated from `Cesium-Lab/gnc` (`py-gnc/cesium/...`) with history preserved.
Astro-specific pieces (Julian dates and time systems, Earth-defaulted gravity and
dynamics, orbital plotting) stay in gnc.
