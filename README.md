# Data of the geovox gallery

Small files that the examples of [geovox](https://geovox.readthedocs.io/en/latest/gallery/index.html) download. Read them with `numpy.load`.
Seismic is stored in 8 bits (0 to 255), enough to look at. Arrays are `[x, y, z]`, z down.

| File | Content | From | License |
| --- | --- | --- | --- |
| `f3.npz` | F3, Dutch North Sea, every third inline and crossline and every second time sample: `seismic`, `salt` (above 128: salt), `horizon`, `unconformity`. `wells` are made-up paths with `velocity` logs of the survey. | [F3 demo](https://terranubis.com/datainfo/F3-Demo-2023), dGB Earth Sciences, TerraNubis | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| `channels.npz` | Synthetic: folds and two faults added to a flat channel model. `seismic`, `faults` (1, 2), `channels` (a number for each), `horizon` | [cigChannel](https://doi.org/10.5281/zenodo.10791151), Wang, Wu and Zhang, 2024 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `channels-low.npz` | The same model with a low-frequency wavelet and noise: `seismic` | as above | CC BY 4.0 |
| `volcano.npz` | A grid of 45,000 tetrahedra: `points`, `cells`, `stress` | computed for this example | CC BY 4.0 |
| `ore.npz` | An ore deposit: `grade` in blocks, `ground`, drill holes as `path` and `assay` | computed for this example | CC BY 4.0 |
| `reservoir.npz` | A faulted reservoir grid: `corners` of each cell, `porosity` | computed for this example | CC BY 4.0 |
| `rocks.npz` | Folded and faulted rock units as closed bodies: vertices and faces of each | computed for this example | CC BY 4.0 |
| `flow.npz` | Groundwater flow to a well: `velocity`, `clay` (above 0: inside a lens) | computed for this example | CC BY 4.0 |
| `tunnel.npz` | Stress around a tunnel: `centers`, `stress` tensors, the `wall` as a mesh | computed for this example | CC BY 4.0 |
| `fractures.npz` | Fractures on a fold: `sites`, `normals`, the `fault` and the `layer` | computed for this example | CC BY 4.0 |
| `traps.npz` | The top of a layer: `depth`, the `trap` that each place feeds, `colors` | computed for this example | CC BY 4.0 |
