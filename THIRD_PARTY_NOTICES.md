# Third-party notices

This engine started as the `thermoelectric_sns_snse_discovery/` folder of
https://github.com/NischalRaj16/thermoelectric-discovery-engine and was moved here with its
commit history on 2026-12-05. It contains no code from the KRICT-DATA upstream of that
repository; the only third-party code is the vendored `elements.py` below.

## `src/tesd/_vendor/elements.py` — Christoph Gohlke (BSD 3-Clause)

Redistributed under the BSD 3-Clause licence. The notice below is reproduced from the file
header as that licence requires.

```
Copyright (c) 2005-2019, Christoph Gohlke
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice,
  this list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of the copyright holder nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

## KRICT DFT table (optional, not included)

`src/tesd/dft_descriptors.py` can read KRICT-DATA's `Results_Summary_Final.xlsx` (from
`1_predicting_new_compositions/` of the thermoelectric-discovery-engine repository) to build
optional band-structure descriptors, and reuses the Sn-vacancy supercell values from the upstream
`feature2.py`. The table is not included: the upstream repository has no explicit licence grant.
Put a copy at `data/raw/krict/Results_Summary_Final.xlsx` (or set `TESD_KRICT_TABLE`) only if
you have the right to use it. The "dft" feature group is off, so the deployed models do not need
it. Cite Lee et al., J. Am. Chem. Soc. 2022, 144, 13748 if you use those descriptors.

## TEGNet (reference check only, not vendored)

`ml_pipeline/run_device_check.py` loads TEGNet's published SnSe and SnS emulators from a separate
clone of https://github.com/airannims/TEGNet (Apache-2.0; Li et al., *Nature* 2026,
doi 10.1038/s41586-026-10223-1). It re-declares TEGNet's small network layout and normalisation
so the weights can be loaded; no TEGNet files are copied here.

## Materials Project (optional phase context)

`src/tesd/stability.py` queries the Materials Project API (data CC BY 4.0; cite Jain et al.,
APL Mater. 2013, 1, 011002) with the user's own key and caches the responses in
`config/mp_cache_systems.json`.

## Datasets (not included)

Raw and processed data are not in this repository (`data/` is gitignored). Sources and their
terms are listed in [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md) and the README's data credits.
The trained models in `models/` were fitted on those data.
