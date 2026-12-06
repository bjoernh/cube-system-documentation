# Specifications

The handbook chapters are distilled from — and kept honest against — the original
design documents below. They are reproduced here as written (only links to
non-public project trackers were turned into plain text, and private host names
replaced by examples). Where a chapter and a spec disagree, the chapter describes **what the
shipped code actually does today**; the [Deviation report](deviation-report.md)
catalogues every known gap between spec and implementation.

| Document | What it covers |
|---|---|
| [System Design Specification (v5)](system-design-spec-v5.md) | The whole system: components, control plane, lifecycle, parameters, remote rendering. |
| [System Design Specification (v6 delta)](system-design-spec-v6-delta.md) · [(v6, self-contained)](system-design-spec-v6.md) | Resident apps, two-axis pause, display power, event subscription (§5.13). |
| [System Design Specification (v7)](system-design-spec-v7.md) · [(v7.1 errata)](system-design-spec-v7.1.md) | The compositor: layers, overlays, transitions. The most recent system spec. |
| [libcube Specification (v4)](libcube-spec-v4.md) | The app-facing C++ API, the internal backends, and the validation criteria. |
| [cubekit Specification (v1)](cubekit-spec-v1.md) | The Rust SDK. |
| [ledcube-py Specification (v1)](ledcube-py-spec-v1.md) | The Python SDK. |
| [cubego Specification (v1)](cubego-spec-v1.md) | The Go SDK. |
| [DRM/KMS driver concerns (v2)](drm-kms-driver-concerns-v2.md) | Design notes for the kernel driver — push-display semantics, device selection, bitstream versioning. |
| [Porting from Cube 1.x](porting-to-cube-2.0.md) | The step-by-step guide for migrating a `matrixserver`/`libmatrixapplication` app to libcube. |
| [Deviation report](deviation-report.md) | An audit of where the implementation diverged from the specs. |

Each later system spec builds on the earlier ones; where they disagree, the newer
one wins, and the handbook chapters describe what the code does today.

> **Historical drafts** (SDS v1–v4, the v1 internal-architecture note, review
> threads) are not part of this book.
