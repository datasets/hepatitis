<a className="gh-badge" href="https://datahub.io/core/hepatitis"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

About one in five of the 155 hepatitis patients died, and a low level of albumin, a protein made by the liver, marked who was most at risk: 11 of the 18 with the lowest levels died, against 3 of the 75 with the highest. Each row is one patient, with age, symptoms, blood test results and whether they lived or died. It is a classic small dataset for teaching survival prediction.

## Data

This dataset was found on [OpenML - hepatitis](https://www.openml.org/d/55)

Donor: G.Gong (Carnegie-Mellon University) via Bojan Cestnik Jozef Stefan Institute Jamova 39 61000 Ljubljana Yugoslavia

### Attribute information

* bilirubin: 0.3 - 8.0
* alk_phosphate: 26 - 295
* sgot: 14 - 648
* albumin: 2.1 - 6.4
* protime: 0 - 100. Empty for the 67 patients where the source marks it as missing (`?`). One patient has 0 in the source file, which may mean no figure; it is kept as the source gives it.
* sex: 139 female and 16 male, as OpenML labels them. This may be the wrong way round: the original UCI file has only the codes 1 (139 patients) and 2 (16), and its notes list "male, female" in that order.
* class: live or die
* others: true - false

Data is located in directory `data`

`data/hepatitis.csv`

## Preparation

This script should be run using Python 3.

Scripts are in directory `scripts`

`scripts/main.py`

## License
Licensed under the [Public Domain Dedication and Licence][pddl] (assuming
either no rights or public domain licence in source data).

[pddl]: http://opendatacommons.org/licenses/pddl/1.0/