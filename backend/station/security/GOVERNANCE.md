# Windows 7 station vulnerability exception governance

The Go 1.20/Windows 7 station binary is an explicit, time-bounded
compatibility exception. Windows 7 and Go 1.20 are end of life. This document
does not represent a long-term security claim.

## Scope and ownership

Every ID in `win7-govuln-allowlist.txt` is covered by this record:

- **Owner:** Sherzod, station maintainer
- **Last review:** 2026-12-19 (advisory review; previous advisory reviews 2026-11-20, 2026-10-22, 2026-10-09; release review 2026-08-22, agent 1.1.0)
- **Next review:** 2027-01-19, and before every station release
- **Evidence:** the CI `station-vulnerability-scan` job retains the exact
  Windows/386 binary build metadata and `govulncheck -mode=binary` report.

The owner must remove a resolved ID rather than renewing it. Any new ID must
be reviewed before it is added to the allowlist and inherits this record only
after that review records its affected component and mitigations in the pull
request.

## Current exception classes and exit conditions

| IDs | Why retained | Exit condition |
| --- | --- | --- |
| All `GO-*` IDs other than `GO-2026-5024` | They are reachable findings in Go 1.20.14's end-of-life standard library. Their fixed releases require leaving the Go 1.20 family. | Retire Windows 7 and rebuild the client on a maintained Go release, or provide a separately supported Win7-compatible client whose binary scan no longer reports the ID. Until then, every release must also have a passing real-machine evidence bundle validated by `security/run_win7_smoke.sh`; this is a compatibility gate, not a security exit. |
| `GO-2026-5024` | The station uses `golang.org/x/sys/windows` for DPAPI and registry access. The fixed version is `v0.44.0`; it cannot compile with Go 1.20. The highest tested compatible version is `v0.30.0`, which remains affected. | Adopt an `x/sys` release containing the fix that builds and passes the Windows/386 tests under Go 1.20, or meet the standard-library exit condition above. Until then, retain a passing real-machine evidence bundle validated by `security/run_win7_smoke.sh`; it does not remove this vulnerability exception. |

## Required release evidence

Before release, build exactly with `CGO_ENABLED=0 GOOS=windows GOARCH=386`
using Go 1.20, then retain the binary-mode `govulncheck` report. Run the real
smoke test on a Windows 7 VM or machine: execute `-selftest`, verify DPAPI
sealing/unsealing and registry hardware-ID behavior, verify cross-machine
DPAPI rejection, and run the station's owned-HTTPS connection path. Follow
`win7_smoke_checklist.md` exactly and archive the resulting evidence bundle
only after `security/run_win7_smoke.sh EVIDENCE_DIRECTORY` accepts it. Linux
tests and cross-compilation can validate the harness contract, but cannot prove
the Windows behavior.

## What the 2026-08-22 review added

Seven standard-library IDs — `GO-2026-5026`, `GO-2026-5972`, `GO-2026-6088`,
`GO-2026-6089`, `GO-2026-6090`, `GO-2026-6091`, `GO-2026-6218` — were disclosed
between the previous review and the 1.1.0 release. Every one is fixed only in
Go 1.25.13 / 1.26.6 / 1.27, so all seven fall under the first exception class
above: no fix exists inside the Go 1.20 family that Windows 7 requires. The
per-ID affected component and the reason each exposure is bounded are recorded
inline in `win7-govuln-allowlist.txt`, next to the entries themselves.

None of them is newly *reachable* because of 1.1.0. That release did add a
local HTTP server that now starts before enrolment, and an update client that
downloads over TLS — so `net/http`, `crypto/tls` and `net/url` findings deserve
restating rather than assuming: the listener is bound to `127.0.0.1` and its
only client is the browser on the same machine, and the update download goes to
the same single owned origin the agent already used, over the same bounded
transport, with a SHA-256 checked before anything is written into place.

## What the 2026-10-09 review added

Thirteen standard-library IDs — `GO-2026-6599`, `6600`, `6603`, `6604`, `6605`,
`6607`, `6608`, `6609`, `6610`, `6611`, `6612`, `6613`, `6617` — were published
on 2026-10-08. Every one is fixed only in Go 1.26.9 / 1.27.2, so all thirteen
fall under the first exception class above. No agent code changed and no agent
was released; this review exists because the scanner's database moved. The
per-ID reasoning is inline in `win7-govuln-allowlist.txt`.

Eleven of them cannot be driven in this binary: two concern features Go 1.20
does not have (`os.Root`, ECH), four concern code the agent does not use
(`html/template`, file serving, multipart forms), and five are HTTP/2-only
while the agent speaks HTTP/1.1 in both directions. `GO-2026-6610` deserves the
emphasis: it describes a reverse proxy with an HTTP/2 upstream and an HTTP/1
client, which is exactly what the agent would be if `netclient.NewTransport`
ever enabled HTTP/2. That setting is therefore a security control, not a
tuning choice, and `transport_test.go` guards it.

Two have a real code path. `GO-2026-6605` and `GO-2026-6613` both involve
`CONNECT`, and the loopback handler forwards any method to the upstream through
the shared transport. Only a process already running on the classroom PC can
send one — page script cannot issue `CONNECT`, and the listener is bound to
`127.0.0.1` — and that process can already call the proxy directly, so the
exposure is a wrong response on the same PC's kiosk rather than new access.
The accepted follow-up is to answer `405` to `CONNECT` in `internal/proxy` in
the next agent release; it is a behaviour change to the shipped binary, so it
takes a `VERSION` bump and the release evidence below rather than riding along
with an allowlist edit.

## What the 2026-10-22 review added

One standard-library ID, `GO-2026-6809` (CVE-2026-111943), was published on
2026-10-21 and is fixed only in Go 1.26.10 / 1.27.3, so it falls under the
first exception class above. No agent code changed and no agent was released.

Unlike the 2026-10-09 batch, none of which could be driven from off the PC,
this one sits on the check every outbound connection relies on. Go 1.26.10
drops any chain through eight eMudhra intermediates (EM DV / OV / EV TLS CA -
G3B and - G3C, EM OV CS CA - G3B and - G3C), all cross-signed by Sectigo's
"AAA Certificate Services", which Microsoft's root programme includes for
Server Authentication. The agent sets no `RootCAs`, so Go 1.20 hands every
chain to the Windows chain engine, and there only Windows' own Disallowed list
would reject these intermediates. Whether Microsoft lists them, and whether a
given Windows 7 PC still fetches that list, is outside our control. Every
outbound connection depends on that check:
the kiosk proxy, enrolment and token refresh, diagnostics and the updater. The
updater matters most. As the station README says, its integrity is a SHA-256
over TLS: the manifest and the binary come from the same origin, so TLS
origin authentication is the only control on the code a classroom PC runs
next.

Exploiting it needs two things at once: a certificate for `drivergo.uz` issued
under one of these intermediates, and an on-path position between the
classroom PC and Cloudflare. `drivergo.uz` itself chains through Google Trust
Services (WE1 → GTS Root R4 → GlobalSign Root CA), not through any of the
eight.

The accepted follow-up, in the next agent release, is to apply the same
eight-hash filter in `netclient` through `tls.Config.VerifyConnection`, which
Go 1.20 supports. That removes the exposure on every PC whatever its Windows
update state. The scanner will still report the ID, because it keys on the
toolchain version, so the allowlist entry stays until the exit condition above
is met. Like the `CONNECT` fix, the filter changes the shipped binary, so it
takes a `VERSION` bump and the release evidence below. Signing releases with a
key held offline, already named as the updater's next step, would take the Web
PKI out of its trust path entirely, provided the agent checks that signature
against a key it carries itself.

This is an accepted exception, not a remediation. The exit condition is
unchanged: retire Windows 7 (or ship a separately supported Win7 client) and
rebuild on a maintained Go release.

## What the 2026-11-20 review added

One standard-library ID, `GO-2026-6859` (`net/http` `MaxBytesReader` response
header race on oversized HTTP/1.1 bodies), is fixed only in Go 1.26.11 /
1.27.4, so it falls under the first exception class above. The station's
listener is bound to `127.0.0.1` and serves only the local kiosk browser on the
classroom PC; the maintained backend API has already been upgraded to Go
1.26.11.

## What the 2026-12-19 review added

Five standard-library IDs are fixed only in Go 1.26.12 / 1.27.5, so they fall
under the first exception class above: `GO-2026-7037` (allocations parsing
RFC 2231 media-type parameters), `GO-2026-7039` (`mime/multipart`
Content-Disposition memory pinning), `GO-2026-7049` (HTTPS-proxy connection
pooled under the target host), `GO-2026-7051` (IDNA hostname CPU) and
`GO-2026-7052` (trailer deduplication in the HTTP/2 server path behind
`ReverseProxy`). None of them can be driven by someone off the PC: the agent
never parses forms or multipart bodies, its local listener is plain HTTP/1.1
on `127.0.0.1`, its outbound transport is HTTP/1.1-only and dials only the
configured hosts over TLS, and its only plain-HTTP request is the loopback
status probe, which is never proxied. The allowlist entries record the
reachable path for each ID. The maintained backend API moves to Go 1.26.12
and `golang.org/x/net` v0.64.0 in the same change.

Authenticode signing and reputation work remain required before any claim of
long-term operational compatibility. This repository does not perform live
signing and must never contain a certificate or private key.
