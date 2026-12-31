# Binding - tiferet-stocks

**Project:** tiferet-stocks
**Repository:** https://github.com/greatstrength/tiferet-stocks
**Status:** Confirmed

This file is the local phone book, not the process. The governing collaboration process remains the Tiferet framework's `docs/collab/` documentation. Do not fork those process docs into this repository.

## Strands

| Fact | Value |
|---|---|
| Trunk branch | `main` |
| Prototype branch | `v1.x-proto` |
| Build branch | `v1.x-proto-build` |
| Prototype strand active | yes |
| RFP id prefix | `TSTK1` |
| RFP major | `1` |
| Next freeze id pattern | `TSTK1-FREEZE-<nnn>` |

`v1.x-proto` is the prototype branch for beta releases, product testing and review; its current beta is v1.0.0b1. `v1.x-proto-build` is the build line for features needed immediately. Features that are on the build line and not yet on the prototype are marked intended in the core domain documents.

`TSTK1` is this repo's id prefix: tiferet-stocks, major 1. `TSTK1-RFP-001` through `TSTK1-RFP-006` are in the prototype. `TSTK1-RFP-007` through `TSTK1-RFP-010` are open.

## GitHub

| Fact | Value |
|---|---|
| Owner / repo | `greatstrength/tiferet-stocks` |
| Project | Tiferet Framework- Feature Release (#2) |
| Project node id | `PVT_kwDOCKXjws4A7Y85` |
| Project URL | https://github.com/orgs/greatstrength/projects/2 |

Project #2 is the org project used by the other Tiferet libraries. It supplies the size and release-tracking fields used for trunk TRD planning. Field ids are unique to the project, not to this repo; re-resolve them with `gh project field-list 2 --owner greatstrength` before use.

## Project field ids (project #2)

- Status (`PVTSSF_lADOCKXjws4A7Y85zgvs_j4`): Backlog=`f75ad846`, Ready=`08afe404`, In progress=`47fc9ee4`, In review=`4cc61d42`, Done=`98236657`
- Priority (`PVTSSF_lADOCKXjws4A7Y85zgvs_no`): P0=`79628723`, P1=`0a877460`, P2=`da944a9c`
- Size (`PVTSSF_lADOCKXjws4A7Y85zgvs_ns`): XS=`eff732af`, S=`9592a5a3`, M=`9728cbdc`, L=`c53df028`, XL=`7b141a16`
- Estimate (`PVTF_lADOCKXjws4A7Y85zgvs_nw`): number
- Start date (`PVTF_lADOCKXjws4A7Y85zgvs_n4`)
- End date (`PVTF_lADOCKXjws4A7Y85zgvs_n8`)

## Milestone title shapes

- Prototype drafting round: `vX.Y.0bN`
- Trunk release: `vX.Y.Z`

## Ownership

| Role | Holder |
|---|---|
| SME | Ledger, since 2026-12-30, through the `tif-ai` GitHub account |
