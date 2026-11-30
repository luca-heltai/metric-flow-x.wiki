[Wiki home](https://github.com/luca-heltai/metric-flow-x/wiki)

## Released datasets and reproducibility

Run `./scripts/download_datasets.sh` from the repository root to install the checksum-pinned release data under the expected `notebooks/` paths. Use the manifests to identify the asset, source file, units and exact hash in new benchmark receipts.

| Asset | Contents |
| --- | --- |
| `metric_flow_x_datasets_si_v1.tar.gz` | Ready-to-use SI solver meshes and original source trees with their original unit metadata. Eleven meshes were regenerated. |
| `cerebral_datasets_v2.tar.gz` | Two cerebral network VTK files. |
| `paper_inputs_v1.tar.gz` | Additional paper inputs, including the liver mesh previously absent from the checkout. |

[Dataset release](https://github.com/luca-heltai/metric-flow-x/releases/tag/datasets-final-version-v1) · [SI manifest](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/datasets/datasets_si_v1.json) · [Paper input guide](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/reproducibility.md)

The 43-case paper matrix defines current-code templates and receipts for controlled reruns. A successful prepare-only run or short MMS smoke checks the infrastructure. Reproducing archived results requires matching the historical inputs, including older mesh hashes where they differ, and comparing the actual outputs. [Runner and manifest PR #31](https://github.com/luca-heltai/metric-flow-x/pull/31) · [Canonical experiment manifest](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/reproducibility/manifest.json)

## ADAN56 reference-area correction

The legacy `56_adnr.vtk` and `56_adnr_new.vtk` had the diastolic areas of vessels 59 and 60 exchanged. In vessel 60 the incorrect area was `1.445e-5 m²` instead of approximately `3.150e-5 m²`. The original run failed near 0.275498 s as reported vessel Mach number approached the sonic regime in that branch. Setting all capacitances to zero still failed at about 0.2618 s. Restoring the two areas, with RCR values unchanged, let the reported run reach 1.2 s. PR #17 adds area/radius checks and synchronizes the tutorial input. [Dataset report #12](https://github.com/luca-heltai/metric-flow-x/issues/12) · [Correction PR #17](https://github.com/luca-heltai/metric-flow-x/pull/17)

The historical audit found 39 of 77 segments tapered in `56_adnr.vtk`. The companion `56_adnr_new.vtk` omitted endpoint radii, as did the matching tutorial input inspected at the time. Identical geometry and common arrays therefore do not establish the same reference-area profile. Record the exact dataset variant for comparisons. [Schema audit #27](https://github.com/luca-heltai/metric-flow-x/issues/27) · [ADAN56 tutorial](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/tutorials/04_adan56/README.md)

## svVascularize 10k unit correction

The original conversion treated a centimetre/second tree as SI. Lengths and radii were 100× too large and converted volumetric flows 10⁶× too large. With fixed pressure drop, this flow conversion error makes derived resistances 10⁶× too small relative to the correctly converted version. In the legacy export, the effective parallel outlet resistance was about `1.6e4 Pa·s/m³`, versus `1.2e8 Pa·s/m³` for the different ADAN56 network. The old 10k root radius was 45.7 mm and the tree volume 28.6 L. Converting the source units gives 0.457 mm, approximately 0.029 mL and a design flow of 0.625 mL/s. [Legacy 10k analysis #13](https://github.com/luca-heltai/metric-flow-x/issues/13)

The current converter reads `unit_system` metadata, supports explicit unit overrides, and converts length, radius and design flow before deriving area and terminal coefficients. The release includes the corrected meshes and updates the historical oversized interior boundary marker to `300655` for these datasets. Use the released SI files directly. Explicitly record inlet, pressure and wall coefficients when regenerating. The legacy parameter file contained three inlet definitions, of which the last took effect. [Converter and dataset PR #20](https://github.com/luca-heltai/metric-flow-x/pull/20) · [Regeneration command](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/README.md#svvascularize-units)

## Network input contract and open schema questions

| Data | What to preserve |
| --- | --- |
| Geometry and IDs | Preserve line connectivity, orientation, `vessel_id` cell IDs and `boundary_id` point IDs. Use geometric length for the discretization. |
| Wall reference | Use `a_d` or the linear-radius taper defined by positive `r_in` and `r_out`. Linear interpolation of area gives a different profile. Keep incident-branch values independent at a junction. |
| Other wall data | The VTK reader still requests `a0`, `r_d` and `L`. `a0` is retained metadata for the wall reference discussion. `E`, `h_wall` and the pressure datum belong to the selected constitutive model. |
| Terminal data | Legacy VTK point arrays are supported. Parameters mode takes defaults and keyed CSV overrides without those arrays. [Terminal configuration](https://github.com/luca-heltai/metric-flow-x/wiki/Inflow-and-terminal-boundary-data#rcr-parameters-and-the-zero-capacitance-limit) |

The square-root loader at `5f347e7` still uses `vessel_id` as an index into the source property arrays. Reordered or sparse IDs and multi-cell vessels therefore require explicit mapping and tests before any schema migration. As a concrete example of redundant metadata, the older bifurcation stores `L = 0.085 m` for each daughter while its geometric length is approximately 0.120208 m. The audit also encountered binary VTK, VTK 5.1 offset/connectivity syntax and XML PolyData outside the historical validator's parser path. Rejecting those parse paths does not establish invalid input data. [Current property construction](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/source/blood_flow_system.cc#L1918-L1950) · [Audit and loader discussion #27](https://github.com/luca-heltai/metric-flow-x/issues/27)

The canonical source fields, interpolation order and import format are still under discussion. Candidate encodings include endpoint values in cell data, or a representation with separate connectivity and discontinuous field DOFs. Compare orientation reversal, refinement, discontinuous junction values and noncontiguous IDs before changing inputs. The public wall-reference API already exposes the implemented profile. [Schema discussion #27](https://github.com/luca-heltai/metric-flow-x/issues/27) · [Reference-area API issue #98](https://github.com/luca-heltai/metric-flow-x/issues/98) · [Coupling reference area](https://github.com/luca-heltai/metric-flow-x/wiki/Checkpoints-and-one-way-coupling#wall-reference-area)
