# The range of invisible inflation: a physical floor and a monetary ceiling

Code, data and pre-analysis plan for a paper by Caio A. F. Cunha (independent researcher, ORCID
[0009-0008-2153-901X](https://orcid.org/0009-0008-2153-901X)) on invisible inflation: the part of the
growth of nominal spending per person that is absorbed by real growth per person instead of showing up
as higher prices.

When the money supply grows as fast as productivity, prices stay flat, the price index reads zero, and
no one notices the fall in prices that did not happen. The paper measures that part as a range, for the
world and for each country from 1971 to 2024. The ceiling is the growth of private nominal spending per
person, in current money. The floor is the growth of the energy used by the private sector per person,
in joules, machines and human beings included. Neither uses a price index; official statistics enter
only as a check that should fall inside the range.

## Status

| Stage | State |
|---|---|
| Pre-analysis plan | `pap/invisible_inflation_pap.tex`, version 1.0, deposited on Zenodo ([doi:10.5281/zenodo.25260199](https://doi.org/10.5281/zenodo.25260199)) and frozen in the tag `pap-v1.0`, before any series used in the calculation was downloaded |
| Data | not yet downloaded; sources and licenses in `data/README.md` |
| Code | not yet written; order of the scripts in `code/README.md` |

The design is descriptive. The range is a measurement under stated assumptions, not a causal estimate.

## Repository

- `pap/`: the pre-analysis plan, and the dated files that fix the details of each stage before it is run.
- `data/`: the raw data files, once downloaded, with their sources.
- `code/`: numbered scripts that reproduce every number.
- `DATA_SHA256SUMS.txt`: SHA-256 checksums of every data file.

## License

Code under the MIT License. Text of the plan: Creative Commons Attribution 4.0 International
(CC BY 4.0), as in the Zenodo record. Each data file keeps the license of its source, listed in
`data/README.md`.
