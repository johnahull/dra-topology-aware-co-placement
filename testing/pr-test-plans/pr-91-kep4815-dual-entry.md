# PR #91 test plan and evidence matrix: KEP-4815 dual entries

Upstream PR: [ROCm/k8s-gpu-dra-driver#91](https://github.com/ROCm/k8s-gpu-dra-driver/pull/91)

Use the [live runbook](live-runbooks/pr-91-kep4815-live.md) when the lab is
ready. Its command entry point is `TEST_FEATURES=dra make run-tests` in
[`k8s-dra-harness`](https://github.com/johnahull/k8s-dra-harness), with
`DRA_HARNESS_CONFIG` pointing at a copied, mode-specific `examples/pr91` YAML.
Each host-mode or VF-count change needs a new node-local PCI inventory.

## Current contract

- A non-VF amdgpu GPU without active VFs is published as one compute device
  and one direct-VFIO device with the same PCI identity. Their only shared
  counter is capacity-1 `fn-<BDF>` in `pf-<BDF>-counter-set`.
- The Helm chart creates separate `gpu.amd.com` compute and
  `gpu.amd.com-vfio` classes. With AutoPartition it also creates
  `gpu.amd.com-spx` for whole-GPU extended-resource requests.
- A GIM PF is not advertised. Each eligible GIM VF is a distinct VFIO
  device. GIM VFs and pre-bound VFIO PFs consume no shared counter.
  `vf-slots` is not published anywhere.
- VFIO devices omit `partitionProfile`. GIM VF memory, CU, and SIMD
  capacities follow the current PF-source/active-VF-count calculation;
  that is not a claim that the guest's actual CPX profile is known.
- A PF with active VFs or an unreadable `sriov_numvfs` is withheld from
  PF passthrough. Invalid counts are covered with fake sysfs rather than
  by trying to corrupt kernel-maintained sysfs on a live node.
- A direct PF claim records its original binding. Restart while held
  publishes its VFIO entry alone; release returns the PF to amdgpu and
  republishes both entries and their counter. An unreadable checkpoint
  fails startup with VFIO enabled and quarantines publication with it off.

Accurate publication of a GIM VF's actual partition profile remains
[issue #139](https://github.com/ROCm/k8s-gpu-dra-driver/issues/139).
The real Kubernetes allocator test was split into draft PR #133; live
scheduler tests below remain part of PR #91 validation.

## Current run matrix

Results below are from the 2026-12-01 run. Source checks used driver commit
`09fd79a`; the deployed driver image was `pr91-16f49dd`
(`sha256:e73ecba6efcc78c065181fbb532e76bb11af421fe1ac6f18ed966ec50591c9cd`).
The commits after the image changed the Helm chart or tests; the current chart
was packaged and exercised live. See the evidence paths in each row.

| ID | Test and method | Required result | Status |
|---|---|---|---|
| A-01 | Run driver `go test ./...`, race tests, vet, golangci-lint, Helm DeviceClass script; run harness unit tests and host-inventory self-check. | All pass on pinned commits. | PASS 2026-12-01; Go 1.27.3, golangci-lint 2.15.0. Harness unit tests used the dirty checkout documented below. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/` |
| H-01 | Capture PCI inventory and current ResourceSlices on MI300X with amdgpu and no VFs; harness `mi300x-dual`. | Exactly one compute/VFIO pair per eligible PF, BDF-stable names, matching capacity, one function counter per pair, no `vf-slots`. | PASS 2026-12-01; 8 PFs published as 16 entries with one `fn-<BDF>` counter each and no `vf-slots`. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h01-amdgpu-dual/` |
| H-02 | Inspect rendered and live DeviceClasses; harness strict class snapshot. | Compute class excludes VFIO; VFIO class excludes compute; guarded `isVF` selector resolves only on VFIO. | PASS 2026-12-01; live compute, VFIO, and AutoPartition classes checked. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h01-amdgpu-dual/deviceclasses-before.yaml`, `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h04-amdgpu-auto/deviceclasses-after.yaml` |
| H-03 | Real scheduler allocation in both sibling orders on a PF-safe platform; use PR #133 allocator test with saved MI300X slices as supplemental evidence. | Same-BDF siblings never allocate together; a different eligible GPU can be selected. | NOT RUN 2026-12-01; skipped per user instruction to skip direct-PF tests. |
| H-04 | Harness `mi300x-auto` with both feature gates. | SPX and partition candidates have valid mutex counters, no synthetic VFIO sibling, `gpu.amd.com-spx` exists, all slices stay within API limits. | PASS 2026-12-01; live SPX/partition classes and 48 candidates checked. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h04-amdgpu-auto/` |
| H-05 | Harness `mi300x-gim` at one VF and one supported multi-VF count. | GIM PF absent; each eligible VF has `isVF=true`, no counter/profile, stable BDF, capacity divided by active VF count; allocation exhausts at the number of VF devices. | PASS at one VF 2026-12-01: 8 GIM VFs published and claims exhausted at 8. Multi-VF BLOCKED: each PF reports `sriov_totalvfs=1`. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h05-gim-one-vf/`, `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h06-gim-zero-vf/sriov-capability-before.txt` |
| H-06 | Drain and configure zero GIM VFs; inspect publication directly. | No GIM PF or VF device is advertised; restoring a supported count and restarting restores VF discovery. | BLOCKED 2026-12-01: GIM rejects writes to `sriov_numvfs`; `vf_num=0` means maximum available (one here); no host AMD SMI tool/library is installed, and a matching userspace build for GIM 9.4.0.K was not available to verify safely. The attempted write made no changes. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h06-gim-zero-vf/` |
| H-07 | Harness `mi300x-gim-vmi`, with guest SSH verification. | VMI runs, guest sees AMD VF, deletion releases the claim and preserves original VF binding. | PASS 2026-12-01 (MI300X); run used the harness's uncommitted KubeVirt guest/readiness fixes documented below. See [evidence](/home/jhull/dra-test-work/evidence/pr91-20261201-mi300x-gim-vmi/h07-results.md) |
| H-08 | Back up and corrupt an idle node's checkpoint; restart with VFIO on, then off, then restore. | Gate-on startup fails; gate-off publishes no devices; exact backup restores normal publication. | PASS 2026-12-01; gate-on failure, gate-off empty publication, byte-identical restore, and republish verified. Evidence: `/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/h08-checkpoint/` |
| H-09 | Harness `mi350p-qualify` on each of two disposable PFs, one at a time. | Direct claim binds VFIO; release returns amdgpu, PCI config remains readable, and both entries/counter return. | NOT RUN 2026-12-01; skipped per user instruction to skip direct-PF tests. |
| H-10 | Harness `mi350p-direct` after both PFs qualify. | Both exclusion orders, targeted active-claim restart, and both two-claim release orders pass without stale binding, checkpoint, or ResourceSlice state. | NOT RUN 2026-12-01; skipped per user instruction to skip direct-PF tests. |
| H-11 | Optional `mi350p-prebound` and `mi350p-direct-vmi`. | Pre-bound PF remains VFIO-only without capacity/counter; PF VMI result separates guest aperture/boot from driver Prepare/CDI success. | NOT RUN 2026-12-01; skipped per user instruction to skip direct-PF tests. |

The MI300X profile deliberately creates **no full-PF VFIO consumer**.
[Prior MI300X testing](../results/xe9680-mi300x-gim-vf-session-2026-06-02.md)
found that a VFIO reset could leave PCI config space unreadable until reboot.
Direct-PF tests were skipped per user instruction. H-03/H-09/H-10/H-11 remain
`NOT RUN`; unit and harness checks do not substitute for live full-PF coverage.

## Coverage of every PR commit

| Commit(s) | Evidence |
|---|---|
| `c058cbb`, `1afd1b6`, `6437df2` | H-01 dual publication, names, and counters; A-01 component tests. |
| `af74265`, `66f8061`, `a18f7e3` | H-05 one-VF publication and PF suppression; H-06 zero-VF blocked by host controls; A-01 malformed-count and active-VF fake-sysfs tests. |
| `a9dc084`, `b3e6069` | H-01 confirms function-only counters; H-03 live scheduler sibling exclusion not run because direct-PF tests were skipped. |
| `2690589`, `900bff9` | H-02 Helm and live classes, guarded `isVF` selection. |
| `a4790cd`, `ecfd60c`, `16f49dd` | H-05 absent inferred profile and correct MI300X per-VF capacity; A-01 capacity unit tests. |
| `134c99e`, `0f857dc` | H-08 checkpoint recovery; H-09/H-10 direct bind/restart/release not run per user instruction; A-01 rollback/failed-release component tests. |
| `23bb916` | A-01 Helm/GIM readiness script; H-08 gate toggles and plugin restart with GIM loaded using the current chart. H-07 used the pre-existing lab startup override. |
| `3245de0` | A-01 full Go test suite covers the SR-IOV count-overflow test. |
| `09fd79a` | A-01 Go tests, vet, and golangci-lint cover the simplified VFIO selector test. |

MI300X GIM PF CU/SIMD inputs in the current table are 304/1216. MI325X
and MI355X have separate mappings; **MI350P is not mapped in this PR**.
For MI350P, record the actual PF PCI ID first. If it is unmapped, the
driver omits CU/SIMD capacity and logs a warning; report that as a
support gap rather than silently passing capacity accuracy.

## Evidence and sign-off

Final cleanup on 2026-12-01 confirmed the DRA DaemonSet is 1/1 Ready, the
ResourceSlice contains eight GIM VFs, both DeviceClasses are present, the GIM
KMM module is available 1/1 with `vf_num=1`, all eight PFs remain at one VF,
and no ResourceClaims or VMIs remain. The Helm gates are restored to
`AutoPartition=false` and `VFIOPassthrough=true`. Full snapshot:
`/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/final-host-state.txt`.

The harness was at commit `08bd088e85941d1af341f961a3bb145d104fc679` with
uncommitted changes in `internal/kubevirt/guest.go` (retry transient guest SSH
readiness), `internal/kubevirt/workload.go` (SATA cloud-init CD-ROM), and
associated tests. H-07 used those changes; they are harness-side test support,
not PR #91 driver changes. Checkout details are recorded in
`/home/jhull/dra-test-work/evidence/pr91-20261201-remaining-tests/harness-checkout.txt`.

For H-06, GIM's documented `vf_num=0` selects the maximum VF count supported by
PCI, so it means one VF on this host rather than zero. AMD SMI documents a
separate API for setting a count from zero through the supported maximum
([SR-IOV example](https://instinct.docs.amd.com/projects/amd-smi-virt/en/latest/how_to/examples/amdsmi_sriov_vf_example.html),
[GIM `vf_num` semantics](https://github.com/GPUOpen-LibrariesAndSDKs/MxGPU-Virtualization/blob/master/docs/gim_runtime_configuration)).
The host has no AMD SMI tool or library; its GIM build is 9.4.0.K, and a
matching userspace build was not available to verify safely. The rejected
sysfs write did not change VF state.

Store each run under
`/home/jhull/dra-test-work/evidence/pr91-<date>-<commit>/` with:
node inventory, feature gates and Helm values, image digest, before/during/after
ResourceSlices, DeviceClasses and ResourceClaims, driver logs, CDI specs,
host binding and VF-count snapshots, counter reports, and VMI/guest output.
For every row record `PASS`, `FAIL`, `BLOCKED`, or `NOT APPLICABLE`, the
reason, and its evidence path. The run is clean only when harness-owned
consumers and claims are gone and host bindings match the phase baseline.

Earlier MI355X and MI300X sessions predate the latest review fixes. Their
raw evidence is referenced in the Git history of this file and in
[`testing/results`](../results/); treat it as background, not a current
acceptance result.
