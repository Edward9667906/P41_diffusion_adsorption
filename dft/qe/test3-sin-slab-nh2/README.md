# Test 3 — small NH2 SiN slab (reserved)

Status: NOT STARTED. Runs only after Test 1 and Test 2 pass
(see repo-root `PROGRESS.md` for the fixed order).

Plan: build a thin SiN slab with NH2 termination (ASE or VESTA from
the beta-Si3N4 CIF in `dft/inputs/Si3N4.cif`), 15-20 Angstrom vacuum,
bottom 2 layers fixed, dipole correction, PBE-D3(BJ), PAW full set
(pslibrary kjpaw) at the cutoff converged in Tests 1-2. Check
k-points beyond Gamma (e.g. 2x2x1) before trusting adsorption
energies. Prebuilt surface inputs in `dft/inputs/surfaces/` may be
reused after aligning PP/cutoff/D3 settings.
