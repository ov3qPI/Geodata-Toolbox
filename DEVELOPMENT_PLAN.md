# Proposed development plan

This plan assumes a new application, not an update. Confirm that no existing application identity must be preserved before selecting an application ID or signing association. The specification remains the complete target; the milestones are increments, not a reduced replacement specification. Follow `DEVELOPMENT_WORKFLOW.md` throughout; milestone completion requires owner-confirmed local testing where applicable.

## 0 — feasibility and acceptance contract
- Determine the actual GeoLibre schema and collect real, non-sensitive fixtures; do not infer it from the filename extension.
- Establish minimum/target Android API, supported ABIs, installed SDK platform and available build tools; confirm actual versions on the phone. The supplied device context reports aarch64, 6 GB RAM, Kotlin, JDK 21, aapt2, D8, and apksigner, but the current environment must be checked. The full device context must not be committed.
- Evaluate pinned Android-compatible dependencies: GeographicLib Java for ellipsoidal geodesic primitives; offline CRS engine and datum resources; vector adapters; partial-reading NetCDF classic and NetCDF-4/HDF5 options. Treat these as candidates until compiled and tested. Establish redistribution compatibility with CC0 project-owned code and retain dependency notices. Do not assume desktop or Termux shared libraries can be loaded by an installed APK.
- Define operation-specific error tolerances and numeric domains, global polygon topology and ambiguity conventions, output-format representability, and behavior when provider guarantees cannot be established. Record open questions instead of choosing silent simplifications. Check the exact-antipode and over-hemisphere cases early.
- Spike memory-bounded NetCDF access, WGS84 geometry operations, and safe document replacement capabilities early; these are major feasibility risks even though their production UI comes later.

## 1 — executable foundation
- Establish the shared no-Gradle Termux/Linux CI build and branch-validation foundation defined in `DEVELOPMENT_WORKFLOW.md`. Prove the complete local build package and command, establish versioning and acceptance evidence, and prepare the release workflow. Keep release publication disabled until the owner approves activation and signing is configured and verified.
- Define immutable source feature identity, lossless original coordinates versus normalized calculation coordinates, geometry types and ring orientation, dimensional presence, attribute cell states, hierarchy, and style/provenance. Separate app-computed derived properties from user attributes.
- Implement testable coordinate normalization, geodesic direct/inverse/distance/bearing/area, initial GeoJSON adapter, read-only native file loading, workbench selection and reference identity, home/tool-station shell, diagnostics, and new-file export. Do not advertise incomplete formats or operations as implemented.
- Acceptance: load a small GeoJSON fixture, select it, measure it on the ellipsoid, export a new compatible file, reopen it, and demonstrate that the original was not modified. Exercise this workflow on the actual phone. Include negative tests, including nonfinite coordinates and distinct original coordinates normalizing to the same point.

## 2 — shared map and session engine
- Build ellipsoidal orthographic and dynamically centered AEQD projections, shared viewport and selection models, map interaction, layer order, styling overrides, adaptive geodesic edge drawing, far-side visibility and hit-testing, framing, and pane behavior. Keep map data separate from exported geometry.
- Benchmark panning, rotation, zooming, poles, antimeridian, antipode, and large feature sets on the phone. Track the specified 30 FPS target; report measured performance, not an assumed frame rate.
- Implement independent batch snapshots, result revisions, include/exclude, preview, repeat export, editing undo/redo, and single-active-station lifecycle. Add resource-aware workers, pause/cancel and foreground execution with notification and wake management.

## 3 — transactional IO and format coverage
- Complete safe staged exports, provider capability checks, source fingerprint checks, three-slot checkpoint rotation and recovery, cut/copy retry semantics, and Android file association, sharing, directory access, and new-file destinations. Test failure and interruption between every commit stage. No destructive fallback for a provider without proven atomic replacement.
- Implement KML, KMZ, GPX, shapefile ZIP, GeoLibre, and complete GeoJSON adapters, conversion, CRS transformation and coordinate-list IO. Add per-format loss previews and explicit approvals. Validate round trips with fixtures, hierarchy, mixed geometries, styles, null/absent attributes, Z/M, normalized export alerts, and unsupported metadata handling. Scope ZIP/XML parsing against malformed and oversized inputs.

## 4 — editors and search
- Build the cumulative attribute and geometry editors, exact vertex operations and validity warnings, row/column/cell behavior, clipboard, derived properties, and undo/redo.
- Build feature search and Danbooru-style query parser, query validation, directory scanning with cancellation, geodesic proximity and containment, and workbench transfers. Add split/combine tools using the shared transaction engine.

## 5 — geometric tools
- Implement measurement, coordinate notation conversion, regular and antipodal polygon generation, path segmentation, cropping, spatial filtering, convex hull, smallest enclosing circle, Chebyshev center/circle, and bounded geodesic Voronoi. Use shared batch/preview/export infrastructure; do not introduce independent persistence models.
- For complex operations, design and verify algorithms on the WGS84 ellipsoid with explicit tolerances. Test holes, concavities, invalid geometries, poles, antipodes, coincident versus geographically equivalent coordinates, over-hemisphere interiors, generated Z/M semantics, and inherited attributes. Where no algorithm meets the contract, record the blocker and leave the tool unavailable rather than substitute an unverified approximation.

## 6 — NetCDF inspector and production validation
- Implement regular lat/lon grid detection, metadata, bounded partial reads, zoom-adaptive vector contours, missing-data masks, band sampling, and incremental line/polygon export with extent and native resolution controls. Test on representative >1 GB ETOPO-style data without loading the whole dataset.
- Validate resumable exports, storage pressure, thermal/battery behavior, lock-screen and foreground service behavior, removable storage, offline execution, and installer/update compatibility on the actual phone.
- Audit every requirement row against test evidence. No final completion claim until unresolved requirements are accounted for.

## Initial unknowns
- Actual GeoLibre format definition and representative files.
- Numerical error tolerances for each optimized ellipsoidal operation; some global cases may need explicit interpretation.
- Actual Android API/SDK and availability of a compatible native Rust/NDK toolchain, offline CRS resources and large-file NetCDF libraries.
- Which real storage providers, if any, support provably atomic replacement via the app's available APIs.
- Stable application ID and versioning conventions; verify the signing association recorded in `SIGNING.md`, including the owner-supplied certificate fingerprint.
