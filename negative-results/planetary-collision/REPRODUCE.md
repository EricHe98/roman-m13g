# Reproduce the collision search and the TYC 5360-1167-1 follow-up

## Offline check

Use Python 3.12 with NumPy, pandas and SciPy. Matplotlib is needed only to draw the figure. We tested Python 3.12.14 with NumPy 2.5.5, pandas 3.1.2, SciPy 1.18.1 and Matplotlib 3.11.2. In a fresh clone, from the repository root, with those packages already installed, run

```sh
cd negative-results/planetary-collision
python verify.py
python figure.py
```

The verifier checks all 1,556 ledger rows from the compressed 5,243-star table, every archived run and visit, the injection summary, seasonal re-ranking and alternate tolerances, the optical and radial-velocity comparisons, the two-source fits, localization, empirical floors and failure of the joint test. It requires no network or cache. It prints the measurements, including the unsuccessful checks. The figure uses the same functions and overwrites `figure.png`. Font rasterization can vary across systems.

- `optical.json.gz` contains camera/night medians, both quality selections, ASAS-3 aperture measurements, reduced Gaia epochs and catalogue parameters, and SHA-256 hashes of the seven follow-up input files. Time fields are defined in the [journal](JOURNAL.md).
- `visits.npz` contains median sky maps, without raw detector frames. Axis order is visit-band, source, north, east. Source zero is the target scene and the other ten rows follow `controls`. Pixel scale is 1.375″. Values are in units of a magnitude-10 source on the native pixel area. `meta` gives nominal median MJD, WISE band and eligible frame count. `frames` lists contributing scan and frame identifiers. `counts` gives valid centre samples per star. `mags` contains control W1/W2 magnitudes.
- `ir.json` preserves the original archive snapshot. Only the visit lists and catalogue fields are inputs to the corrected ledger. Legacy derived fields in that file use the earlier window and time origin. For corrected scores use `leads.csv`. The original 6d5555f version remains in Git.

## Refresh just the follow-up

Install requests and Astropy as well (tested with 2.34.2 and 8.0.3). From this report directory run the following in a separate working copy. They replace the two compressed products. The image refresh transfers roughly 2.5 GB from the public IRSA bucket and retains smaller cutouts in the ignored cache.

```sh
python followup.py
python images.py
python verify.py
python figure.py
```

Sources include Gaia Archive TAP and DataLink, ASAS-3, [Kim’s fixed Zenodo record](https://zenodo.org/records/25629309), IRSA Gator and TAP, and [NEOWISE on S3](https://irsa.ipac.caltech.edu/cloud_access/). Downloads are reused from `data/cache/vet31/` at repository root. Use an empty cache to refresh. Survey services can change ordering, data or availability. Compare measured results and frame identities before replacing any snapshot. Independent retrieval of the full discovery screen is separate.

## Original all-sky search

Run these steps from the repository root using the project virtual environment. Replace `.venv/bin/python` with the path to your Python interpreter as needed. Archive stages cache under `data/raw/gaia-epoch/` and `data/raw/wise-collision/`, and rerunning a stage resumes missing files. Expect several hours for a cold cache, mostly Gaia epoch photometry and NEOWISE cones; the archives reset connections often, and the scripts retry.

1. `.venv/bin/python negative-results/planetary-collision/query_dippers.py` queries Gaia DR4 `vari_summary` in chunks, joins `gaia_source`, and writes `dippers.csv` (12,834 main-sequence dippers; the identifier chunks run to 7×10¹⁸).
2. `.venv/bin/python negative-results/planetary-collision/fetch_epoch.py` applies the trimmed-range and colour–magnitude band cuts and downloads 5,243 epoch light curves. `epoch.py` first caches the three benchmark curves that classification prints.
3. `.venv/bin/python negative-results/planetary-collision/classify.py` measures sustained dips and prints the three benchmark light curves first. The archived `classified.csv.gz` is this stage's output.
4. `.venv/bin/python negative-results/planetary-collision/ir.py` fetches NEOWISE, AllWISE, and 2MASS for all 1,556 sustained-dip stars and writes `ir.json` with every visit. Then `.venv/bin/python negative-results/planetary-collision/ledger.py` applies the non-overlapping baseline test and builds `leads.csv`.
5. `.venv/bin/python negative-results/planetary-collision/inject.py` injects synthetic dips into real quiet curves. It needs the epoch cache from stage 2.
6. `.venv/bin/python negative-results/planetary-collision/vet.py` pulls ZTF DR24 series for the top leads, and `.venv/bin/python negative-results/planetary-collision/spherex.py HD166191 ASASSN-21qj 2995576720721521280` measures the SPHEREx spectra.
