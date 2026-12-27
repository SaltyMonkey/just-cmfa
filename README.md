# Just CMFA Slim

An unofficial slim build of [Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid)
with patches from [JustClash Core Slim](https://github.com/SaltyMonkey/justclash-core-slim).
This repository contains build scripts and patches; the app and embedded mihomo
sources are downloaded during preparation. This project is not affiliated with
MetaCubeX and is not an official CMFA release.

## Differences from JustClash Core Slim

- **TUN patches are excluded.** Android VPN, upstream TUN stack selection,
  gVisor, and the `foss,with_gvisor,cmfa` tags are preserved in both Android flavors.
- **Router CI, CLI-only, and `0012` patches are excluded:** router build
  workflows, `mihomo yq`, and the `/connections/count` API are omitted; Android
  builds use [build.yml](.github/workflows/build.yml) with Go `1.27`.
- The core comes from the submodule pinned by the selected CMFA revision rather
  than tracking mihomo's `Alpha` branch independently.

## Differences from upstream CMFA

EasyTier, Tailscale, ZeroTier, TrustTunnel, Hysteria 1, ShadowQUIC, OpenVPN,
ShadowsocksR, HTTP `/debug`, core self-updates through the API, per-rule miss
tracking (`missCount`/`missAt`), and extraction of `BundleMRS.7z` are disabled.
The bundle archive is also excluded from APK downloads. Regular rule providers,
including individual MRS files, remain supported. Hysteria 2, Shadowsocks, and
Snell are retained. Android VPN and TUN handling are unchanged.

Providers skip invalid or disabled proxy entries and log a warning. An update
with no usable nodes fails and preserves the previous list. An explicitly
configured unsupported outbound remains a configuration error.

Other changes, including patches from [JustClash Core Slim](https://github.com/SaltyMonkey/justclash-core-slim):

- SOCKS5 supports `resolve-destination: true` for local TCP destination resolution,
  `ClientHandshake` rejects non-zero `REP` status codes (upstream PR #3673),
  and SOCKS5 UDP decoding is bounded strictly to received datagram bytes.
- `load-balance` groups support `strategy: least-connections` and
  `strategy: time-rotation` (10-minute window per healthy member).
- Proxy providers accept single-object and array Xray JSON configurations
  (plain JSON or Base64, including UTF-8 BOM), skipping unsupported/invalid
  outbounds and rejecting placeholder-only lists while leaving Clash YAML/JSON,
  sing-box JSON, and share links unchanged.
- Atomic fake IP persistence (deferring range-mismatch flushes until the new
  pool serves), URL-test and fallback provider selection fixes, URLTest
  unexpected HTTP status and `unified-delay` second-`HEAD` timeout fixes
  (upstream PRs #3648 and #3623), and XHTTP compatibility (including Xray
  obfuscated padding defaults from upstream PRs #3645 and #3647) plus HTTP/2
  dial coalescing per address and `packet-up` `request.GetBody` replay.
- Xray `raw` transport normalization to `tcp` in VLESS, VMess, and Trojan share links.
- Browser User-Agent generators follow the two-week Chrome and Firefox release
  cycles with fixed `MSEdgeUA` spacing (Xray-core PR #7725) and replace the
  legacy Chrome 5–70 list in `common/convert/util.go`; REALITY and JLS fallbacks
  send browser navigation headers via `xhttp.TryDefaultHeadersWith(..., "nav")`.
- `BuildWebsocketHandshakeState` drops HTTP/2 ALPS extensions when forcing
  HTTP/1.1 (Xray-core PR #7539), and uTLS client constructors (including
  REALITY and JLS) set `DynamicRecordSizingDisabled = true` (Xray-core PR #7661).
- REALITY advertises client version `26.11.9` instead of `1.8.2` for testing
  server-side `minVer` checks. Only the advertised version changes; this does not
  provide full feature compatibility with Xray `26.11.9`. ML-DSA-65 certificate
  verification (`mldsa65Verify`) is not implemented for REALITY (the uTLS ML-DSA
  patches cover standard TLS 1.3 `CertificateVerify`). Passing the version check
  does not add REALITY `mldsa65Verify` or guarantee a successful connection.
- Updated uTLS profiles (`Chrome 155–159`, `Edge 157–158`, `iOS 26` / `Safari 26.3`,
  `Firefox 156/160/161/162`, and `edge` in the `random` pool), uniform Chrome extension
  shuffling, retained secondary classical key-share private keys, TLS 1.3 ML-DSA
  support on Go 1.27, and ECH, session-resumption, record-read, and stdlib TLS
  cleanups. The dependency replacements are applied to all three CMFA Go modules.
- Provider refresh/backoff hardening: single overdue startup refresh, 0–5% jitter,
  half-interval retry deadlines on HTTP `401`/`404`/`410`/`429`, tripled backoff,
  `size-limit` rejection before parsing, and `Last-Modified` / `If-Modified-Since`
  caching alongside `ETag`.
- Health-check deduplication and concurrency cap (20), guarded and snapshotted
  `HealthCheck.proxies` (upstream PR #3239), probing a failed node before
  refreshing the group's remaining filtered members, and merging extra
  health-check filters per URL.
- GeoData & updater improvements: custom `.dat` validation without requiring `CN`,
  `GeoIP.dat` preservation during MMDB lookup, generation-cached `GEOSITE` matchers
  without retaining raw category slices, a concurrency cap of 2 on cold GeoData
  parses, HTTP `2xx` checks on initial geodata and UI downloads (with 48 MiB /
  10,000-entry UI archive caps), and resilient periodic GEO updater retries.
- DNS, transport, controller, and logging fixes: serialized WireGuard device
  replacements, DoQ dial coalescing and stream ownership tracking, immediate DoT
  connection close on context cancellation, gRPC (`gun`) per-stream cancellation
  on close or `RoundTrip` error (upstream PR #3212), DHCP DNS error
  caching/backoff/locking, IPv6 `2001::/80` validation for `LookupIP4P`, `407`
  HTTP proxy connection close with unread request bodies, the
  `custom-certificates` config key, HTTP controller limits, a non-zero initial
  `/memory` response, cancellation and signed 32-bit `timeout` parsing on delay
  tests (upstream PRs #3317, #3622, and #3623), WebSocket interval validation,
  control-frame handling (`Ping`/`Pong`/`Close`), serialized writes, and
  disconnect cleanup (upstream PR #3624), cleanup of idle TPROXY UDP sockets,
  local socket-exhaustion retry stops, startup `INFO` logging at all log levels,
  and skipping unobserved `DEBUG` formatting.
- A 32 KiB limit on temporary HTTP/2 send buffers and timer cleanup on closed
  HTTP/2 connections in both HTTP client implementations. `patches/http/stable/`
  is selected for `metacubex/http v0.1.x` (currently pinned by CMFA), while
  `patches/http/alpha/` (including serialization of stream-slot checks and
  `HEADERS` writes against `SETTINGS ACK`) is selected automatically if CMFA
  updates to `metacubex/http v0.2.x`.
- Fewer temporary allocations when decoding MRS domain/IP rules and
  single-threaded zstd decoding.
- Default HTTP `User-Agent` uses `mihomo/<version>` for both profile fetches and
  core requests; **Override -> Providers -> Send HWID** (`Do not modify` /
  `Send`) adds `x-hwid` (`ANDROID_ID`), `x-device-os`, `x-ver-os`, and
  `x-device-model` headers for subscription fetches and HTTP `proxy-providers`.

Patch numbering is preserved for comparison with the reference project.
Router CI/CLI patches (`0001`, `0015`, `0099`, `0100`, `alpha/0063`), patch
`0012`, `patches/disabled`, `patches/unfinished`, and standalone benchmarks are
excluded; patch `0026` retains the benchmarks from its pinned upstream PR and
downstream tests, and patch `0045` omits `hub/route/connections_count.go` (and its `count` test case) and
keeps its manager test helper locally in `websocket_cleanup_test.go` because
`0012` is excluded. Application and core versions receive a Slim suffix.

As in upstream CMFA, the core is a pinned revision from mihomo's `Alpha` branch.
Both app flavors use that submodule. Stable builds select a stable CMFA release
and its pinned core; they do not switch to a separate stable mihomo release.
The core revision can therefore differ between the latest Alpha app and an older
Stable app.

### Installation alongside official CMFA

The application IDs are `com.github.just.clash.alpha` for Alpha and
`com.github.just.clash.meta` for Stable. Launcher names are `Just CMFA Slim Alpha`
and `Just CMFA Slim`; full application names are
`Just Clash Meta for Android Slim Alpha` and `Just Clash Meta for Android Slim`
(the main-menu header keeps the upstream title with a `Just Slim Edition` subtitle).
Both variants can be installed alongside official CMFA. Each installation has
separate profiles and settings; use export/import to transfer configuration.
Sign all updates to your build with the same permanent key.

Providers, internal permissions, and control commands use the new `applicationId`.
The Alpha start action is `com.github.just.clash.alpha.action.START_CLASH`;
the Stable action is `com.github.just.clash.meta.action.START_CLASH`.
Stop and toggle actions use the same full names with `STOP_CLASH` and
`TOGGLE_CLASH` endings. Actions are written explicitly in each flavor's manifest,
without substitutions. The activity class remains
`com.github.kr328.clash.ExternalControlActivity`.
Import links using `clash://` and `clashmeta://` are preserved; Android may offer
an app chooser when several clients are installed. Only one Android VPN can be
active per user profile at a time.

### Versioning

The displayed version follows upstream and includes a Slim suffix.
The separate `versionCode` is the number of seconds since
`2020-01-01 00:00:00 UTC` when source preparation starts. Later builds therefore
receive higher codes, including reruns against unchanged upstream sources.
Renaming workflows or resetting run numbers does not reset this code.
CI runs for each channel are serialized; Alpha and Stable have separate app IDs.
The value is recorded in `downstream-version-code.txt`, `DOWNSTREAM.json`, and
release notes. Recompiling an already prepared source tree preserves its code.

## GitHub Actions builds

1. Push this repository to your own GitHub repository with `main` as its primary branch.
2. Add four Actions secrets for **your own permanent signing key**:

   | Secret | Purpose |
   | --- | --- |
   | `CMFA_KEYSTORE_BASE64` | Base64-encoded keystore |
   | `CMFA_STORE_PASSWORD` | Keystore password |
   | `CMFA_KEY_ALIAS` | Key alias |
   | `CMFA_KEY_PASSWORD` | Key password |

3. Run **Sync upstream builds** and select `both`, `alpha`, or `stable`.
   Enable `force` to rebuild unchanged revisions.

Do not send secrets in chat or commit them to Git. The upstream keystore is not
used. Signing material is written after source archiving, is not printed to logs,
and is removed after the build. Publishing requires all four secrets.
Keep a backup of your signing key and reuse it for APK updates.

Upstream is checked daily at 01:00 UTC (04:00 Moscow time):

- Alpha follows CMFA's `Prerelease-alpha` tag and is published under `Prerelease-alpha`.
  Changes to `main` alone do not trigger an Alpha rebuild; the tracked upstream
  revision changes when that tag moves.
- Stable follows the latest stable CMFA release and is published as `<upstream-tag>-slim`.
- Application, pinned core, and builder revisions are compared. Patch changes also
  trigger a rebuild at the next check.
- Expected SHAs are checked before patches are applied. If an upstream ref moves
  between detection and cloning, the build stops.
- Tests for core packages affected by patches run first. Gradle then builds and
  signs APKs using CMFA's standard process. Publishing follows a successful build.

The workflow uses Java 21 and Go 1.27 from MetaCubeX's Android-compatible fork,
with CMFA's Go runtime patches (updated for Go 1.27). Gradle Wrapper, AGP, Kotlin, Android SDK,
NDK, Build Tools, and CMake follow the selected upstream CMFA configuration.
The currently tracked configuration uses Gradle 8.10.2, AGP 8.8.0, Kotlin 2.1.0,
SDK 35, and NDK `29.0.14206865`. Builds use the standard Android environment on
`ubuntu-latest`, as upstream does; Gradle obtains missing SDK components.
There are no separate `setup-android`/`sdkmanager` steps, Build Tools/CMake
overrides, or calls to a separately pinned `apksigner`.
Go dependencies are resolved through modules, as in upstream. APK compilation
and our core tests use no vendoring or `GOFLAGS` override. Dependencies follow
`go.mod` and `go.sum` through the module cache; missing dependencies require
network access.
The Go runtime patches come from upstream CMFA (with `remove_64bits_syscall_on_32bit_linux.patch` updated in `patches/cmfa/0005-update-go-1.27-runtime-patch.patch` for Go 1.27's `os_linux32.go`) and do not restrict TUN.
An upstream change incompatible with the patches or tools fails CI instead of
silently skipping changes.

The original `constant.TestPath` runs separately without the `cmfa` tag:
Android mode deliberately bypasses the path restriction that this test expects.
All tests in the 35 patched packages of the main core module run with the full
Android/Slim tag set, including both upstream tests and tests added by patches.
The package list is `TEST_PACKAGES` in `scripts/common.sh`; update it when adding
a patch affecting another package. The HTTP/2 and uTLS patches have separate
test commands. As in [JustClash Core Slim](https://github.com/SaltyMonkey/justclash-core-slim),
tests use `SKIP_CONCURRENT_TEST=1`, `SKIP_INTEROP_TEST=1`, and `-count=1`.

Each release contains APKs for `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`, and
universal, plus `checksums.txt`, `build-info.json`, licenses, and
`custom-cmfa-source.tar.gz`. The source archive includes the modified app,
embedded core, patched HTTP and uTLS dependencies, Go module manifests, and a builder copy
in `.downstream-builder`; CMake reads the saved core SHA so builds from the
archive do not require `.git` history. Other Go dependencies are downloaded during preparation
and are not bundled in the archive. CA certificates are updated before archiving.
GEO data is downloaded by CMFA's original Gradle task.
Workflows inside the downloaded CMFA source do not run automatically.

## Local preparation and checks

Patch checks require Bash 4+, Git, `jq`, and standard GNU utilities
(`find`, `realpath`, `sha256sum`, `tar`). Python is not used.
These tools are available on Ubuntu GitHub Actions runners. On Windows, use
Git Bash with `jq` installed in `PATH`.
Release operations also require `gh`; signing requires `base64` and `iconv`.

```sh
bash scripts/prepare.sh --upstream-ref Prerelease-alpha --patches-only
```

Prepare sources, resolve dependencies, and run core tests:

```sh
bash scripts/prepare.sh --upstream-ref v2.11.36 --source-dir output/stable --test
```

To reproduce a particular build's version code, pass `--version-code <number>`
using the value in its `build-info.json`. The allowed range is `1`–`2100000000`.
Keep automatic versioning for ordinary new releases; manually assigning a higher
code may prevent subsequent updates from installing.

The destination directory must be empty. Prepared sources remain available for
inspection; the script does not overwrite existing work or publish anything.
The builder does not search for or read local `.env` files, authentication
configuration, or keys. Patch application can be checked on Windows; full APK
builds are configured for Linux GitHub Actions. See `.github/workflows/build.yml`
for the SDK, Go runtime patching, archiving, and compilation sequence.

## License and attribution

Just CMFA Slim is based on
[Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid) and
[MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo), and is distributed
under the [GNU General Public License, version 3](LICENSE). This is an
unofficial distribution, not affiliated with or maintained by MetaCubeX.

- Core and HTTP patches adapt work from
  [JustClash Core Slim](https://github.com/SaltyMonkey/justclash-core-slim),
  Mihomo contributors,
  [Citrus](https://github.com/getmikan/Citrus),
  [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core),
  [mihomo-proxy-ros](https://github.com/Medium1992/mihomo-proxy-ros),
  [prizrak-http](https://github.com/legiz-ru/prizrak-http),
  [MetaCubeX/http](https://github.com/MetaCubeX/http), and
  [heiher/frp](https://github.com/heiher/frp/blob/ip4p/client/ip4p.go).
- uTLS patches draw on [MetaCubeX/utls](https://github.com/MetaCubeX/utls),
  [refraction-networking/utls](https://github.com/refraction-networking/utls),
  [Prizrak uTLS](https://github.com/legiz-ru/prizrak-utls), and
  [Medium1992/utls](https://github.com/Medium1992/utls).
- Browser references include [bogdanfinn/tls-client](https://github.com/bogdanfinn/tls-client),
  [bogdanfinn/utls](https://github.com/bogdanfinn/utls),
  [curl-impersonate](https://github.com/lexiforest/curl-impersonate),
  [Chrome Root Store](https://chromium.googlesource.com/chromium/src/+/refs/tags/155.0.8059.40/net/data/ssl/chrome_root_store/root_store.textproto),
  and [BoringSSL](https://github.com/google/boringssl/blob/a365138ac60f38b64bfc608b493e0f879845cb88/ssl/handshake_client.c#L530).
- Other references include [Xray-core](https://github.com/XTLS/Xray-core/blob/v26.11.9/core/core.go)
  (and PRs [#7539](https://github.com/XTLS/Xray-core/pull/7539),
  [#7661](https://github.com/XTLS/Xray-core/pull/7661),
  [#7725](https://github.com/XTLS/Xray-core/pull/7725)),
  [Xray REALITY docs](https://github.com/XTLS/Xray-docs-next/blob/main/docs/en/config/transports/reality.md),
  and [MetaCubeX/go](https://github.com/MetaCubeX/go).

Those contributions remain the work of their respective authors. Source
references and revisions are retained with the relevant changes in
[`patches/`](patches). This project does not claim sole authorship of
incorporated code or ownership of the original projects, names, or trademarks.

The app and embedded core also include third-party libraries and other
components. Each retains its applicable license, copyright notices, and
attribution requirements. The top-level GPL license does not replace their
individual license texts or remove their notices. Original license and notice
files are retained with the corresponding source, including locally modified
dependencies under `.downstream-deps`.

Each release includes the corresponding source in `custom-cmfa-source.tar.gz`,
with modification details recorded in `DOWNSTREAM.md` and `DOWNSTREAM.json`.
When redistributing, preserve the applicable licenses, notices, and source
availability required by those licenses.

The software is provided without warranty, as described in the applicable
licenses.
