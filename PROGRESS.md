# PROGRESS.md — Muse + Hermes Agent shared status

Single source of truth for this project's progress. Both agents read this
file before starting work and update it when a step finishes. If this file
and any chat disagree, this file wins.

Project: SiH2I2 (P41) adsorption on SiN at 450 °C, trench AR 10.
Goal: DFT activation energy for P41 on NH2 / NH / Si-N-Si / Si-H
terminations, then MD sticking coefficients. Full workflow:
DFT → MD → DSMC → KMC (see `AGENTS.md` and `README.md`).

## How to use this file (rules for both agents)

1. **Pull before you start.** Read this file first. Work from the latest
   `main`.
2. **Update this file with every meaningful step** — a test run, a file
   change, a decision — in the same commit or immediately after, then push.
   Put the new entry at the top of the Activity log with a date.
3. **One agent per file at a time.** If `In progress` below says the other
   agent is working on something, don't touch those files. Claim work by
   writing it in `In progress` before you start.
4. **Record results as summaries, not raw output.** Test name, cutoff /
   k-points, total energy per atom, pass/fail, date. Do not commit raw QE
   `.out` files; keep them on the workstation.
5. **Never invent results.** If a run failed or hasn't happened, write
   that. Placeholder numbers from the protocol docs are not results.
6. **Order is fixed: Test 1 → Test 2 → Test 3 → full slab → adsorption →
   NEB → MD validation.** Do not skip ahead. Test 2 runs only after
   Test 1 passes (see below).
7. **Muse cannot see workstation output.** Muse works from the cloud and
   must not be asked to receive pasted company-workstation results.
   Hermes runs on that workstation and can read outputs directly; it
   reports back here as summaries.
8. **Terminations are exactly four:** NH2, NH, Si-N-Si, Si-H. Do not
   invent coverage numbers; the protocol has no calibrated values yet.

## In progress

- (none — claim work here before starting, e.g.
  `Hermes: Test 1 cutoff sweep, started 2026-12-11`)

## Current status (updated 2026-12-10)

| Step | Status | Note |
|------|--------|------|
| Test 1 — Si bulk SCF + convergence | NOT RUN | Input ready: `dft/qe/test1-si-bulk/test1-si-bulk.in`. Next: run on workstation, then cutoff sweep 30/40/50/60 Ry and k-point sweep 6/8/10. Pass: < ~1 meV/atom between steps. |
| Test 2 — SiH2I2 gas relax | READY, BLOCKED on Test 1 | Input ready: `dft/qe/test2-sih2i2.in`. Do not run until Test 1 passes. Gives E(P41 gas), the reference for all E_ads. |
| Test 3 — small NH2 SiN slab | NOT STARTED | Build with ASE or VESTA from a β-Si3N4 CIF; thin slab, 15–20 Å vacuum, bottom 2 layers fixed. |
| Full slab (3×3 / 4×4) + adsorption | NOT STARTED | After Milestone 1 (Tests 1–3) passes. |
| NEB barriers (P41 + NH2, then NH) | NOT STARTED | After adsorption energies. 6 images × 8 cores first pass. |
| MD (LAMMPS/ReaxFF) sticking coefficients | NOT STARTED | After DFT barriers validate the force field. 723 K. |

## Results log

Fill one line per completed check. Energy per atom is the comparison
number, not the total energy.

| Date | Test | Cutoff | k-points | E/atom (Ry) | Result |
|------|------|--------|----------|-------------|--------|
| — | — | — | — | — | No runs yet (2026-12-10). |

## Environment (confirmed 2026-12-10)

- Quantum ESPRESSO 7.5, MPI build, Linux workstation, 48 cores, 180 GB RAM.
- Pseudopotentials: SSSP 1.3.0 PBE Precision tarball downloaded and extracted to `dft/qe/pseudo/`.
  Three PP files present (matched to input files):
  - `Si.pbe-n-rrkjus_psl.1.0.0.UPF` (Si)
  - `H_ONCV_PBE-1.0.oncvpsp.upf` (H)
  - `I.nc.z_17.oncvpsp4.sg15.v0.upf` (I)
  Note: tarball PP filenames differ from the original `1.0.0` suggestions in the input
  files; `ATOMIC_SPECIES` lines in both Test 1 and Test 2 inputs were updated to match.
- Workstation is company-internal; results stay there, summaries go here.

## Files

- `dft/DFT_protocol.md` — repo DFT protocol (functional, slab, NEB).
- `dft/qe/qe-starter-plan-workstation.md` — plan: test order, pass
  criteria, time estimates.
- `dft/qe/qe-step-by-step-guide.md` — detailed self-checking guide for
  Tests 1–3 (what to run, what to look for, what counts as passing).
- `dft/qe/test1-si-bulk/test1-si-bulk.in` — Test 1 input (plain PBE, 40 Ry, 8×8×8).
- `dft/qe/test2-sih2i2/test2-sih2i2.in` — Test 2 input (PBE-D3(BJ), 50 Ry, Gamma,
  15 Å box). Run only after Test 1 passes.
- `dft/qe/pseudo/` — PP library: `Si.pbe-n-rrkjus_psl.1.0.0.UPF`, `H_ONCV_PBE-1.0.oncvpsp.upf`,
  `I.nc.z_17.oncvpsp4.sg15.v0.upf` (SSSP 1.3.0 PBE Precision).
- `dft/qe/test3-sin-slab-nh2/` — reserved for Test 3 slab build.
- `dft/qe/notes.md` — results log placeholder.
- `md/MD_protocol.md` — repo MD protocol (LAMMPS/ReaxFF, 723 K).

## Agents

- **Muse** (cloud): planning, input files, guides, tracking. Cannot run
  QE or see workstation output.
- **Hermes Agent** (local, on the workstation): runs QE/LAMMPS, reads
  outputs, reports summaries here.

## Activity log (newest first)

- 2026-12-15 — Hermes Agent: 下載並解壓 SSSP 1.3.0 PBE Precision PP tarball 到 `dft/qe/pseudo/`；保留 Si、H、I 三個 `.UPF`，刪除多餘檔案；將兩個輸入檔的 `ATOMIC_SPECIES` 行改為與 tarball 實際檔名匹配（Si: `pbe-n-rrkjus_psl`，H: `H_ONCV_PBE-1.0.oncvpsp`，I: `I.nc.z_17.oncvpsp4.sg15`）。PP 已就緒，Test 1 可在工作站運行。
- 2026-12-11 — Hermes Agent: 建立 `src/` 與 `tests/` 套件骨架；按 `qe-step-by-step-guide.md` 0-3 重新布局 `dft/qe/`（`pseudo/`、`test1-si-bulk/`、`test2-sih2i2/`、`test3-sin-slab-nh2/`、`notes.md`），將 Test 1 + Test 2 `.in` 複製進對應子目錄。Test 1 尚未運行。
- 2026-12-10 — Muse: prepared Test 1 + Test 2 inputs, starter plan and
  step-by-step guide. Created this file and moved the four QE files into
  `dft/qe/` as the canonical shared copies. Test 1 not yet run.
