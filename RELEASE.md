# ieee20305-interop Releases

Releases are made by the `Release` workflow, run by hand with a version bump
or on a pushed `vX.Y.Z` tag.
The section of the version below, up to the `---` that ends it, is the
release's notes.

## How a release is made

1. `make release-prep VERSION=vX.Y.Z` dates the version's section below and
   sets `interop_version` in versions.yaml. Review the notes and commit them
   through a pull request.
2. On the merged `main`, `make release-check VERSION=vX.Y.Z` (and `make ci`)
   verifies it.
3. Run the `Release` workflow on `main` from the Actions tab and pick the
   bump (`patch` by default, `minor` or `major`) that gives `vX.Y.Z`, or tag
   that commit `vX.Y.Z` and push the tag.

The `Release` workflow checks the repository, builds and self-tests every
image natively on amd64 and arm64 (`.github/workflows/selftest.yml`, the same
jobs as CI), pushes exactly the tested images as per-architecture tags, joins
them into a multi-arch index on GHCR, and creates the GitHub release with
`manifest.json`, which lists the index digests and the upstream pins.
Consumers pin the digests. Every adapter with a Dockerfile must be in the
Makefile's `ADAPTERS`, or the release fails.

The `ieee20305-interop-otfabric` image is not part of these releases. It has
its own manual workflow and no releases (`own/go-ieee20305/README.md`).

The notes are the body of the GitHub release, followed by the image digests:
everything after the heading `## vX.Y.Z` up to the next line that is exactly
`---` (`scripts/release-notes.sh vX.Y.Z` prints it). This is the format of
every otfabric repository and the rule of the shared release workflow, so:
one section per version, newest first, each ending with a `---` line, and no
`---` line inside a section. `make validate` (and CI) fails when RELEASE.md
has no notes for `interop_version`; the `Release` workflow fails, before
anything is built, when it has none for the tag.

---

## v0.4.8

**Date:** 2026-12-24
**Previous release:** v0.4.7

Two upstreams and both moved base images are at their latest (issue #30).
The container contract, the fixtures and the declared capabilities are
unchanged. The cross-stack self-test gives the same result as v0.4.7: 108
passed, 0 failed, 7 known upstream bugs (all EPRI, whose pin does not move).

### Changed

- gridappsd: the GridAPPS-D server v0.22.1 (was v0.20.0), commit
  `d9d0aa69`; the client stays at v0.1.0. sep2server now answers a PUT on a
  DER that is not stored with 404 (was an upsert), serves `GET /dc/{id}` and
  each program's DERCurveList, and refuses fewer methods with 405 (its
  CHANGELOG, 0.21.0). The adapter's patch that advertises the
  SubscriptionListLink still applies and is still needed. The capability
  notes link to v0.22.1, and the note on curves is corrected: curves are
  still refused, because the admin API cannot create one, no longer because
  a control's curve link is not served.
- py20305: py20305 v1.3.0 (was v1.2.0), commit `79b1e39e`. It refuses a
  server whose certificate chain is below 112-bit security (RSA under 2048
  bits, EC under 224 bits, SHA-1 or SHA-224 signatures), also under CCM_8.
  A test PKI that a consumer mounts must meet that floor; the one of
  `make pki` does. The hashed lock is unchanged.
- Base images: `debian:trixie-slim` at `sha256:faa19aad…` (was
  `sha256:8aa5a7bf…`) and `python:3.13-slim-trixie` at `sha256:8ecf205d…`
  (was `sha256:168d3a5d…`), in every Dockerfile that pins them and in
  versions.yaml. The gridappsd adapter and `own/go-ieee20305` build with
  `golang:1.26.12-trixie` (was 1.26.8), the latest Go 1.26 patch release.
- envoy: HAProxy `3.0.11-1+deb13u6` (was `deb13u5`), the current Debian
  security update. Debian no longer serves the old package, so the image
  could not be built from the previous pins.

---

## v0.4.7

**Date:** 2026-12-13
**Previous release:** v0.4.6

The upstreams and base images are those of v0.4.6; the published images
are built again from the same sources, under new digests.
`own/go-ieee20305` builds against go-ieee20305 v0.18.1.

### Changed

- `own/go-ieee20305`, the adapter of OT Fabric's own stack, builds against
  go-ieee20305 v0.18.1 (was v0.18.0) and go-ieee20305/tlsccm v0.8.0 (was
  v0.7.0). Its code is unchanged. go-ieee20305 v0.18.1 fixes the agent's
  pricing under CSIP-AUS; the adapter's client does not use the agent.
  tlsccm v0.8.0 keeps 16 of the 64 places of its CCM_8 listener's log
  (stderr) for refused connections and failed handshakes. The
  `ieee20305-interop-otfabric` image is not part of this release
  (`own/go-ieee20305/README.md`).
- otfabric/engineering policy 1.11 (was 1.9): `.otfabric/policy.yaml`,
  AGENTS.md and the policy workflow, now the template of engineering
  v1.11.2 (`otfabric-policy@v1.11.2`). Policy 1.10 and 1.11 add no rule
  for the interoperability profile (OBS-R03 is n/a here). The workflows of
  otfabric/.github move from v3.8.0 to v3.10.0 (`pr-changes.yml`,
  `required-gate`, `upstream-images`, `upstream-candidate`); the actions
  this repository uses are unchanged between them.

---

## v0.4.6

**Date:** 2026-12-09
**Previous release:** v0.4.5

The upstreams and base images are those of v0.4.5; the published images
are built again from the same sources, under new digests.
`own/go-ieee20305` builds against go-ieee20305 v0.18.0.

### Changed

- `own/go-ieee20305`, the adapter of OT Fabric's own stack, builds against
  go-ieee20305 v0.18.0 (was v0.16.0) and go-ieee20305/tlsccm v0.7.0 (was
  v0.6.0), and takes up the changes of go-ieee20305 v0.17.0 and v0.18.0
  and tlsccm v0.7.0 (their RELEASE.md). The adapter's code, commands and
  documents are unchanged; its tests pass with -race. Its server runs no
  aggregator and its client sets no `Metrics`, `Logger` or `RetryPolicy`,
  so the breaking changes of those releases do not apply to it, except
  that the server's `Close` may take up to one second more when work is
  queued (go-ieee20305 v0.17.0). The `ieee20305-interop-otfabric` image is
  not part of this release (`own/go-ieee20305/README.md`); the Own stack
  workflow builds it from the latest go-ieee20305 release.

---
## v0.4.5

**Date:** 2026-12-09
**Previous release:** v0.4.4

Three upstreams and both base images move to their latest releases
(issue #14), and a stopped server starts again in its container (#24, by
Matthew Reed). The container contract, the fixtures and the declared
capabilities are unchanged. The cross-stack self-test gives the same result
as v0.4.4: 108 passed, 0 failed, 7 known upstream bugs (all EPRI, whose pin
does not move).

### Changed

- envoy: Envoy v2.6.0 (was v2.5.0), commit `d0197b3c`. Envoy now names its
  media type `application/sep+xml; csipaus=v1.3` (was
  `csipaus=1.3-beta_storage`) and takes envoy_schema 2.8.0; the CSIP-AUS
  namespace stays `https://csipaus.org/ns/v1.3`. Its notes in the capability
  document link to the source lines of v2.6.0.
- gridappsd: the GridAPPS-D server v0.20.0 (was v0.19.0), commit
  `1007d8df`; the client stays at v0.1.0. v0.20.0 refuses a request under a
  path no route family names with 403 (was 404), serves each program's
  ActiveDERControlList, gives its default FunctionSetAssignments and
  DefaultDERControl an mRID, and makes `POST /upt` manager-only (its
  CHANGELOG). The adapter's patch that advertises the SubscriptionListLink
  still applies and is still needed: v0.20.0 mounts `/edev/{id}/sub` but
  sets no link. The capability notes link to v0.20.0, and the note on
  put-der is corrected: sep2server advertises a DERListLink on every
  EndDevice (since v0.19.0), but a device the adapter provisions through the
  admin API has an empty DERList, so put-der is still not served.
- py20305: py20305 v1.2.0 (was v0.16.2), commit `9ccc8f50`. py20305 1.0
  replaced the `server_2018_compat` flag with a `ServerProfile` and removed
  the attribute from its HTTP client, so `respond` of the adapter, which
  read it, failed (`AttributeError`); that is the failure of the upstream
  candidate test since py20305 v1.0.1. The adapter now passes
  `ServerProfile(base=2018, missing_location_fallback=True)` for
  `--version 2018` and `ServerProfile(base=2023)` for 2023, what the flag
  stood for, and reads the profile. py20305's discovery now gives its HTTP
  client the CSIP-AUS mode it detects, so the adapter no longer sets it.
  The hashed lock is unchanged: py20305's runtime dependencies are those of
  v0.16.2.
- Base images: `debian:trixie-slim` at `sha256:8aa5a7bf…` (was
  `sha256:a72b4433…`) and `python:3.13-slim-trixie` at `sha256:168d3a5d…`
  (was `sha256:09a17cad…`), in every Dockerfile that pins them and in
  versions.yaml. The Debian package pins still resolve.

### Fixed

- envoy: a server stopped and started again in the same container
  (`docker stop` and `docker start`, or a restart policy) looped on
  PostgreSQL's `initdb`, which refuses the data directory the first start
  left ("exists but is not empty"), and never became ready again. The
  server now removes what an earlier start left before it seeds itself from
  its fixture (#24, Matthew Reed).
- envoy, gridappsd: a server killed before it could remove its readiness
  file (`docker kill`, a crash) left it behind, so a restarted container
  could pass the health check before it was ready. Each server now removes
  the file when it starts.
- docs/CONTAINER_CONTRACT.md says that a server started again in its
  container starts as the first time, and `scripts/smoke.sh` checks that
  every server adapter becomes ready again after SIGTERM and `docker start`
  (#24).
- scripts: the checks that piped a command into `grep -q` (fixtures and
  operations an adapter declares, server stdout that is not JSON) read it
  from a here-string instead. Under `pipefail`, `grep -q` could exit before
  the writer finished, which then died of SIGPIPE and failed the check; the
  current shellcheck reports it (SC2337), so `make lint` failed on main.

---
## v0.4.4

**Date:** 2026-12-05
**Previous release:** v0.4.3

The upstreams and base images are those of v0.4.3. The epri image takes a
newer Debian OpenSSL; the other images are unchanged. `own/go-ieee20305`
builds against go-ieee20305 v0.16.0.

### Changed

- epri: the Debian trixie packages `libssl-dev`, `openssl` (build) and
  `libssl3t64` (runtime) are pinned at `3.5.10-1~deb13u1` (was
  `3.5.7-1~deb13u3`), in the Dockerfile and versions.yaml. Debian no longer
  serves 3.5.7-1~deb13u3, so the epri image of v0.4.3 could no longer be
  built (`apt-get` exit 100, "Version '3.5.7-1~deb13u3' for 'libssl-dev' was
  not found"); 3.5.10-1~deb13u1 is the trixie-security version (trixie
  carries 3.5.9-1~deb13u1).
- `own/go-ieee20305`, the adapter of OT Fabric's own stack, builds against
  go-ieee20305 v0.16.0 (was v0.9.1) and go-ieee20305/tlsccm v0.6.0 (was
  v0.4.0), and takes up the fixes of go-ieee20305 v0.10.0 to v0.16.0 and
  tlsccm v0.5.0 to v0.6.0 (their RELEASE.md). The adapter's commands and
  documents are unchanged. Its server refuses a device's post of mirror
  readings of more than 4096 items with 413 (go-ieee20305 v0.16.0). Its
  notification listener (`client.NewNotificationHandler`) now answers a
  notification of a subscription whose previous notification is still being
  handled with 503 and `Retry-After: 1` at once, and the server sends it
  again (go-ieee20305 v0.15.0); a server under test that sends two
  notifications of one subscription at the same time sees that retry. The
  `ieee20305-interop-otfabric` image is not part of this release
  (`own/go-ieee20305/README.md`).
- otfabric/engineering policy 1.9: `.otfabric/policy.yaml`, the policy
  workflow (`otfabric-policy@v1.9.0`) and AGENTS.md (was 1.7). Every Go
  module already declares go 1.26 or later.

---

## v0.4.3

**Date:** 2026-11-30
**Previous release:** v0.4.2

The upstreams and base images are those of v0.4.2. The envoy image takes
two newer Debian packages; the other images are unchanged.

### Changed

- envoy: the Debian trixie packages are pinned at PostgreSQL 17
  `17.12-0+deb13u1` (was `17.11-0+deb13u1`) and HAProxy
  `3.0.11-1+deb13u5` (was `3.0.11-1+deb13u4`), in the Dockerfile and
  versions.yaml. Debian no longer serves `postgresql-17` 17.11, so the
  envoy image of v0.4.2 could no longer be built (`apt-get` exit 100); 17.12
  is the version trixie and trixie-security now carry, and HAProxy
  deb13u5 is the trixie-security update of the pinned deb13u4.
- `own/go-ieee20305`, the adapter of OT Fabric's own stack, builds against
  go-ieee20305 v0.9.1 (was v0.8.0); go-ieee20305/tlsccm stays at v0.4.0.
  go-ieee20305 v0.9.0 is its release for otfabric/engineering policy 1.7: a
  supplemental server `Authorizer` with decision and request reports, a
  client notification report, and callbacks that fail no longer change what
  the library answers; v0.9.1 adds tests only. The adapter configures none of
  the new hooks and runs no agent event handlers, so its commands and
  documents are unchanged. The `ieee20305-interop-otfabric` image is not part
  of this release (`own/go-ieee20305/README.md`).

---

## v0.4.2

**Date:** 2026-11-16
**Previous release:** v0.4.1

The images are unchanged from v0.4.1: the same upstreams, pins and base
images.

### Changed

- The self-test validates the documents it keeps against `schemas/`
  (REQUIREMENTS.md R3.3), in CI and in the Release workflow: the capability
  document of each image after its smoke test, and every result document of
  the cross-stack self-test with `results.json`. Before, only `make documents`
  and the own-stack workflow ran `scripts/validate-documents.py`.
- `scripts/check-versions.sh` (`make versions`) also fails when versions.yaml's
  `images:` and the Makefile's `ADAPTERS` do not list the same adapters.
- versions.yaml's header and AGENTS.md say how the pins work: upstreams by git
  commit, checked after the clone, with no source archive hash; Python
  dependencies by hash in their locks; `images:` lists the published images.
- `ieee20305-interop-otfabric` (OT Fabric's own stack, not in this release or
  its `manifest.json`): its workflow and `own/go-ieee20305/Makefile` resolve
  the latest `tlsccm/vX.Y.Z` release as well as the latest go-ieee20305
  release, the build takes it as `TLSCCM_VERSION` and fails when the module it
  built differs, and the run summary names it. The build runs the adapter's
  tests with the race detector.
- The workflows (CI, Release, the self-test, the own stack) and the Makefile's
  container fallbacks install `jsonschema==4.26.0`; before, the latest
  jsonschema.
- CONTRIBUTING.md's "When CI runs" table says what the Release workflow runs.

### Testing

- `scripts/test_validate_documents.py`: a capability or result document
  without `schemaVersion`, or with a field of the wrong type, fails
  `scripts/validate-documents.py`; valid documents pass. Runs with the other
  script tests (`make unittests`), skipped where jsonschema is not installed.

---

## v0.4.1

**Date:** 2026-11-06
**Previous release:** v0.4.0

### Changed

- `py20305` on v0.16.2 (was v0.16.0), commit
  `9b6e75c7f9f03a110c73c574f6072bf0320a0f3a`. Its new dependency `yarl` is in
  `requirements.in`; the lock is otherwise unchanged.
- `gridappsd` server on v0.19.0 (was v0.18.0), commit
  `a710b7a930e01a62401c7bd4d542f0b0ca9fb54d`. v0.19.0 still never sets
  `EndDevice.SubscriptionListLink`, so `patches/0001` stays, rebased onto the
  new shared EndDevice link decorator (`logEventLinks` in
  `pkg/store/memory/logeventbinding.go`); what it does is unchanged. The
  GridAPPS-D client stays on v0.1.0, its latest release.
- Base images: `debian:trixie-slim` on
  `sha256:a72b4433de1cf7d6bae0c4cee74d0547f58601a643b3375f070c51600d63b6b2`
  and `python:3.13-slim-trixie` on
  `sha256:09a17cad02668ae61ece136b4fd36ac3849e14f670ebedb637ea3e15580525bc`.
  Every upstream is now on its latest release (EPRI v0.2.11 and Envoy v2.5.0
  already were).

### Fixed

- py20305 v0.16.2 fixes the two py20305 entries of `tests/known-bugs.tsv`,
  which are removed ([DERSecurity/py20305#80](https://github.com/DERSecurity/py20305/pull/80)):
  `py20305-csipaus-namespace` (`put-der` against Envoy) and
  `py20305-no-rate-component-link` (`poll-pricing` of `csip-aus`). py20305
  now passes every operation it declares against Envoy and OT Fabric's own
  server.

---

## v0.4.0

**Date:** 2026-11-06
**Previous release:** v0.3.1

### Added

- `own/go-ieee20305` and the manual workflow **Own stack (go-ieee20305)**:
  OT Fabric's own IEEE 2030.5 stack behind the contract, published as
  `ghcr.io/otfabric/ieee20305-interop-otfabric` (`:<go-ieee20305 version>`
  and `:latest`) for others to test against. Server and client, IEEE
  2030.5-2018 and 2023, every operation, `call issue-control`, the events
  `device-registered` and `subscription-created`, CCM_8 and AES-128-GCM. Not
  an independent implementation (`independentEngine: false`), not in this
  release or `manifest.json`.
- The scripts take an image through `ADAPTER_IMAGE_<adapter>`, and
  `results.json` records what an image says of itself (`independent`).
- `schemas/client-result.schema.json` and `scripts/validate-documents.py`:
  `make documents` validates the result and capability documents it keeps.
- `docs/COMPATIBILITY.md`: the pinned upstreams, the cross-stack matrix and
  the known findings.

### Changed

- Layout of the other harnesses: the fixture schema is
  `fixtures/schema/ieee20305-fixture.schema.json` (was
  `schemas/fixture.schema.json`), and `scripts/validate-fixtures.py` checks
  the fixtures (was `scripts/check_fixtures.py`).
- `tests/known-bugs.tsv`: `epri-device-category`, the EPRI client rejects
  the `deviceCategory` of an IEEE 2030.5-2018 EndDevice (seen against OT
  Fabric's own server, which serves it); `py20305-no-rate-component-link`
  now applies to every server that serves CSIP-AUS pricing, not only Envoy.
  The reference images and their pins are unchanged.

---

## v0.3.1

**Date:** 2026-11-01
**Previous release:** v0.3.0

### Changed

- Policy 1.2: build output in `bin/` and `release/`, and shared CI at v3.3.0.

---

## v0.3.0

**Date:** 2026-10-31
**Previous release:** v0.2.0

### Added

- Adds `results.json` in the interop-result-v1 format.
- Policy 1.2: build output in `bin/` and `release/`, and shared CI at v3.3.0.

---

## v0.2.0

**Date:** 2026-10-23  
**Previous release:** v0.1.0

### Summary

Container contract 0.3 and fixture schema 1.1: subscriptions with
notifications, DER responses, log events, DER resources, flow reservations
and pricing, several programs with default controls, and CSIP-AUS dynamic
operating envelopes, each tested as far as each stack allows.

| Image | Server operations | Client operations | Fixtures |
|-------|-------------------|-------------------|----------|
| `ieee20305-interop-gridappsd` (2018, 2023) | register, discover, poll-controls, report, subscribe, respond, log-event, flow-reservation; `call issue-control` | register, discover, poll-controls, report, respond, log-event, put-der, flow-reservation | baseline, csip |
| `ieee20305-interop-envoy` (2018) | register, discover, poll-controls, report, respond, log-event, put-der, poll-pricing | | baseline, csip-aus |
| `ieee20305-interop-py20305` (2018; 2023 without put-der and poll-pricing) | | register, discover, poll-controls, report, subscribe, respond, log-event, put-der, poll-pricing | baseline, csip, csip-aus (2023: baseline, csip) |
| `ieee20305-interop-epri` (2018) | | register, discover, poll-controls, report, respond | baseline |

### Added

- **Contract 0.3** (`docs/CONTAINER_CONTRACT.md`):
  - `subscribe`: the client's HTTPS notification listener
    (`--notify-listen`, `--notify-host`, and `notify.crt`/`notify.key` in
    its `--tls-dir`), the Subscription it posts, and `ok` once a Notification
    arrives.
  - New client operations `respond`, `log-event`, `put-der`,
    `flow-reservation` and `poll-pricing`. `poll-controls` also checks
    default controls and curves.
  - `call issue-control` on a server, through its control socket, so that a
    test can change what a server serves and make it notify.
  - Server events `device-registered` and `subscription-created`.
  - Capabilities name the fixtures, `call` operations and events of each
    role, and the features `defaultControl`, `curves`, `pricing`,
    `messaging` and `flowReservation`.
- **Fixture schema 1.1** (`docs/FIXTURES.md`): several programs, default
  controls, CSIP-AUS limits (`opModExpLimW`, `opModImpLimW`,
  `opModGenLimW`, `opModLoadLimW`), curves, tariffs, messages, and what a
  client sends for its DER, a log event and a flow reservation. New baked
  fixtures `csip` (two programs with default controls, `opModMaxLimW`,
  `opModFixedW`) and `csip-aus` (dynamic operating envelopes as controls and
  defaults, and a time-of-use tariff).
- **gridappsd**: programs in their own FunctionSetAssignments, default
  controls, `opModFixedW`; subscriptions and notifications, with one
  upstream patch that links the EndDevice's SubscriptionListLink
  (`adapters/gridappsd/patches/0001`); events from sep2server's traffic
  capture; `call issue-control`. The client performs `respond`,
  `log-event`, `put-der` and `flow-reservation`.
- **envoy**: CSIP-AUS limits as controls and as each program's
  DefaultDERControl, `opModFixedW`, several programs, tariffs; `respond`,
  `log-event` and `put-der` served; `device-registered`; self-registered
  devices are in Envoy's default site group, so they get the programs too.
- **py20305**: `subscribe` with py20305's own notification server,
  `respond`, `log-event`, `put-der`, `poll-pricing`, and CSIP-AUS limits,
  default controls and curves in `poll-controls`.
- **epri**: `report` (client_test's own MirrorUsagePoint) and `respond`.
- **Self-tests**: `scripts/interop.sh` runs every baked fixture both ends
  declare, the subscribe test with a named client container the server
  notifies, and the event checks; `scripts/smoke.sh` checks every baked
  fixture, `call` and the new operations; `make_pki` issues the
  notification listener's certificate; `make selftest`.

### Known issues

- Subscriptions pass from py20305 to GridAPPS-D only. The GridAPPS-D client's
  listener needs CCM_8 and a client certificate, which sep2server's delivery
  does not offer; Envoy accepts subscriptions from aggregator certificates
  only; EPRI's client has them commented out.
- No baked fixture has curves (sep2server cannot serve them), and no server
  can be seeded with messages.
- Upstream defects in `tests/known-bugs.tsv`: py20305 writes CSIP-AUS
  extensions in an older namespace than Envoy reads (`put-der`), and does
  not model the `RateComponentLink` that CSIP-AUS 1.3 requires in a
  TimeTariffInterval, so it refuses Envoy's tariffs (`poll-pricing`); EPRI's client crashes on GridAPPS-D's long hrefs,
  sends the draft 2.0.4 namespace, and cannot parse Envoy's EndDevice.
- `client run` is not implemented.

---

## v0.1.0

**Date:** 2026-10-22  
**Previous release:** none

### Summary

First release: four IEEE 2030.5 implementations as containers behind one
contract (draft 0.2), with mutual TLS everywhere and self-tests of every
client against every server.

| Image | Upstream | Role | IEEE 2030.5 |
|-------|----------|------|-------------|
| `ieee20305-interop-gridappsd` | GridAPPS-D server v0.18.0 and client v0.1.0 (Go) | server, client | 2018, 2023 |
| `ieee20305-interop-envoy` | ANU Envoy v2.5.0 (Python, CSIP-AUS) | server | 2018 |
| `ieee20305-interop-py20305` | DER Security py20305 v0.16.0 (Python) | client | 2018, 2023 |
| `ieee20305-interop-epri` | EPRI IEEE 2030.5 Client v0.2.11 (C) | client | 2018 |

### Added

- **Container contract 0.2** (`docs/CONTAINER_CONTRACT.md`): `server`,
  one-shot `client <operation>` (`register`, `discover`, `poll-controls`,
  `report`), result documents, events, capabilities with TLS cipher suites,
  exit codes. Servers are seeded by the fixture and provision the devices of
  `--tls-dir/devices`.
- **The baseline fixture**: one device, a DER program with two scheduled
  connect/energize controls, and a metering report; schema and checks
  (`make fixtures`).
- **Self-tests**: `scripts/smoke.sh` per image and `scripts/interop.sh`
  for every client against every server, with a PKI generated per run
  (IEEE 2030.5 certificate profile), refusal tests (a device of another CA,
  an untrusted server, an unprovisioned device), and
  `tests/known-bugs.tsv`, whose stale entries fail the run.
- **Pins**: every upstream at a release and its commit, base images by
  digest, Debian packages by version, Python dependencies from hashed locks;
  `make versions` checks `versions.yaml` against the Dockerfiles.
- **Workflows**: CI (validation and the self-tests on amd64 and arm64), the
  weekly `Upstream candidates` probe, and `Release`.
- `make pki` and `compose.yaml` for running the servers locally.

### Known issues

- The EPRI client crashes polling GridAPPS-D's controls (a 64-byte URI
  buffer overflows on its long hrefs) and cannot parse Envoy's EndDevice
  (the CSIP-AUS element `csipaus:ConnectionPointLink`). Both are in
  `tests/known-bugs.tsv`.
- No adapter implements `subscribe`, `client run` or `call` yet.

---
