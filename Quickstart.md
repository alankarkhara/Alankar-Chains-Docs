# Quickstart

[Documentation home](README.md)

Download **Alankar-Chains-RC3-source-snapshot.zip** and its **.sha256** file from the [version-specific Zenodo record](https://doi.org/10.5281/zenodo.25170731). The archive has no nested project folder, so extract it into its own directory.

```sh
sha256sum -c Alankar-Chains-RC3-source-snapshot.zip.sha256
unzip Alankar-Chains-RC3-source-snapshot.zip -d alankar-chains-rc3
cd alankar-chains-rc3
sha256sum -c SHA256SUMS
python -m venv .venv
. .venv/bin/activate
python -m pip install -r rc3/engine/requirements.txt
python -m unittest discover -s tests -v
python -m unittest discover -s rc3/engine -v
python rc3/engine/controller_demo.py
```

Use Python 3.12 or 3.13. On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` and compare the ZIP's hash using `Get-FileHash -Algorithm SHA256`. The requirements pin NumPy 2.3.5 and SciPy 1.17.0. Expect 22 legacy tests and 31 RC3 tests. The demo uses a seeded synthetic observation callback and shows how the physical, proxy, and explore modes treat the same kind of proposed change differently. Physical mode cannot turn proxy evidence into measured evidence.

To regenerate the deterministic synthetic records:

```sh
python -m experiments.run
python -m experiments.e050
```

The commands write 5,120 RC1 and 3,072 RC2 rows to `results/` (excluding headers). These are simulation records, not independent observations from physical experiments. The E059E replay and Hahn1 evaluator example require separate historical fixtures that are not distributed on Zenodo.
