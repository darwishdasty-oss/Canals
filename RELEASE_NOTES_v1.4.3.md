# Canals v1.4.3 — GVF downstream-control support (release notes)

**Date:** 2026-11-30 · **Type:** maintenance release (one focused fix)
**Fixes:** GVF boundary-condition direction · **Does NOT touch:** Issues #1–#4 (open, retargeted to the v1.4.4 milestone)

## Why this release exists

The independent audit of the IRENG-11027 manuscript found that case CS3 (M1
backwater) produced a physically impossible profile: the imposed control depth
(2.20 m) was applied at the **upstream** end (x = 0) and the GVF equation was
integrated **with** the flow direction, so depths *rose above* the imposed
control level (2.692 m at x = 2000 m) and the water surface asymptoted to
horizontal — the signature of a ponded reach, not of a backwater upstream of a
raised regulator.

In v1.4.2 the only supported integration direction was x = 0 → L from the
boundary depth. v1.4.3 adds `control_location` to `OpenChannelFlow`:

- `'upstream'` (default, unchanged legacy behavior): boundary depth at x = 0,
  integrated over [0, L].
- `'downstream'` (new): boundary depth imposed at x = L (the raised regulator
  level); the GVF equation is integrated **against the flow direction**
  (solve_ivp from L back to 0), so the M1 profile extends upstream from the
  control and decays toward normal depth.

`canals-cli flow-profile` accepts the parallel `--control {upstream,downstream}`
flag. No solver numerics changed; RK45 tolerances unchanged.

## Files changed

| File | Change |
| --- | --- |
| `canals/flow_profile.py` | `calculate_water_surface_profile()` honors `flow_params['control_location']`; new backward-integration branch; docstring updated |
| `canals/cli.py` | `flow-profile` subcommand: new `--control` flag, stored in `flow_params` |
| `canals/__init__.py` | `__version__ = "1.4.3"` |
| `CITATION.cff` | `version: 1.4.3`; `repository-code` updated to the renamed repository; identifiers carry the concept DOI |
| `pyproject.toml` | `version = "1.4.3"`; `[project.urls]` updated to the renamed repository |
| `.zenodo.json` | `version: v1.4.3`; repository URL updated to the renamed repository |

## Campaign re-run (2026-11-29T16:21:51+00:00)

Full six-case campaign re-executed end-to-end on the v1.4.3 code state
(Python 3.12.16, NumPy 2.1.3, SciPy 1.14.1 — environment unchanged).
**Result: 50 checks — 47 PASS, 1 FAIL (c2.7, Kennedy width bound, Issue #1),
1 WARN (c6.7, CLI slow closure, Issue #2), 1 INFO (c2.5) — identical
designation pattern to the v1.4.2 run.**

CS3 corrected profile (Q = 5.0 m³/s, b = 6.0 m, z = 1.5, S0 = 0.00025,
n = 0.014, control 2.20 m at x = 2000 m):

| Station x (m) | Depth (m) | vs independent DOP853 |
| --- | --- | --- |
| 0 (reach start) | 1.719792 | — |
| 500 | 1.837983 | 0.000% |
| 1000 | 1.957640 | 0.000% |
| 2000 (control) | 2.200000 (exact boundary recovery) | 0.000% |

The profile now rises monotonically downstream toward the control and decays
upstream toward y_n = 0.812 m — the canonical M1 shape. CS3 results derived
from the v1.4.2 state (and any archived campaign outputs of that state)
represent the pre-fix behavior; the corrected v1.4.3 campaign outputs (API +
CLI, independently cross-checked with DOP853) supersede them and form part of
the manuscript's verification evidence.

## Upgrade notes

No API breakage: existing callers that never set `control_location` get exactly
the v1.4.2 behavior. Users who previously modeled a downstream control should
set `control_location='downstream'` (or pass `--control downstream`) and re-run;
profiles for that configuration will differ from v1.4.2, and the v1.4.2 output
was physically incorrect for that configuration.
