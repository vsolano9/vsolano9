# Victor

I'm building [Irismere](https://thechosenvictor.com/showcase/irismere), a voxel adventure on my own Rust engine. Alongside it I make small developer tools, games and 3D kits, and fix bugs in the open-source projects I depend on.

## Tools I maintain

**[vision-lens](https://github.com/vsolano9/vision-lens)** ([0.1.1 on PyPI](https://pypi.org/project/vision-lens/0.1.1/)). Exact local eyes for coding agents: an MCP server and CLI that reads screenshots, renders and video frames. One call returns the picture at native scale, every text line with its box, and measured defects (cut or colliding text, low contrast, near-miss alignment, seams, blank areas) with magnified crops, so an agent can check its own UI work instead of guessing. It also measures pixels, compares before and after, and finds every copy of an icon. `uvx vision-lens serve` on Windows, Linux and macOS; nothing leaves the machine.

**[limitbar](https://github.com/vsolano9/limitbar)** ([v2.5.1](https://github.com/vsolano9/limitbar/releases/tag/v2.5.1)). A Windows 11 taskbar widget that shows how much of your plan usage limits you have used. Five providers work with no setup, and you can add your own sources: a JSON HTTP endpoint mapped to bars, or a script or file that produces Limitbar's JSON format. It can also show CPU, memory, GPU, disk and network load. One 0.6 MB native Rust exe, read-only with your existing sign-ins.

**[heavy-gate](https://github.com/vsolano9/heavy-gate)** ([v1.0.1](https://github.com/vsolano9/heavy-gate/releases/tag/v1.0.1)). `heavy run -- cargo build` waits for a free slot and enough free RAM before it starts, so parallel sessions and scripts on one machine start their builds and renders a few at a time instead of all at once. Windows, Linux and macOS, one small Rust binary, no service, no network requests.

**[mcp-standby](https://github.com/vsolano9/mcp-standby)** ([v1.0.0](https://github.com/vsolano9/mcp-standby/releases/tag/v1.0.0)). Keeps stdio MCP servers on standby: with a compatible cached manifest, it answers `initialize` and the tool, prompt and resource lists without starting the real server until the first call that needs it. The Windows 11 reference setup used under 1 MB of private memory before the server started. Windows, Linux and macOS, one small Rust binary, for any stdio MCP client.

**[agent-grid](https://github.com/vsolano9/agent-grid)** ([v1.4.0](https://github.com/vsolano9/agent-grid/releases/tag/v1.4.0)). A native macOS app that opens four real terminal sessions per grid in one maximized window, with up to six grids in tabs. Each grid remembers its command-line tools and working folder.

**App Store submission preflight** (maintenance). Four separate CLIs that check a [fastlane `deliver`](https://docs.fastlane.tools/actions/deliver/) tree, or the app sources behind it, before App Store Connect sees it. The three Node tools have no runtime dependencies, run offline and exit non-zero, so they can gate CI. They are released and kept working with bug and security fixes.

| Tool | What it checks | Install |
| --- | --- | --- |
| [metaproof](https://github.com/vsolano9/metaproof) | Localized metadata text: required files, field lengths, the ASO keyword field, URLs. Safe `--fix` for keyword separators and duplicates. | npm `metaproof@0.6.1`, Action `vsolano9/metaproof@v0.6.1` |
| [screenproof](https://github.com/vsolano9/screenproof) | Screenshot and app-preview files: dimensions, format, counts, locale folders, video codec, duration and audio. | npm `screenproof@0.7.0`, Action `vsolano9/screenproof@v0.7.0` |
| [localeproof](https://github.com/vsolano9/localeproof) | Locales the app ships (`*.xcstrings`, `knownRegions`, `*.lproj`) against the locales the listing promises. | npm `localeproof@0.1.0`, Action `vsolano9/localeproof@v0.1.0` |
| [claimproof](https://github.com/vsolano9/claimproof) | What the screenshots say: Vision OCR read back and compared with String Catalogs, `.strings`, Swift literals and the price you pass in. macOS only. | Clone, build the OCR helper with `swiftc`, run with Python 3.10+ ([v0.1.1](https://github.com/vsolano9/claimproof/releases/tag/v0.1.1)) |

## Games and 3D kits

- **[Irismere](https://thechosenvictor.com/showcase/irismere)** (in development). Third-person voxel adventure for Windows: renderer, voxel world, simulation and tools in Rust on wgpu. No public build yet.
- **[Shiftland](https://github.com/vsolano9/shiftland)**. Tectonic-plate puzzle for GitHub Game Off 2026, with its source. [Play it in the browser](https://thechosenvictor.itch.io/shiftland).
- **[A Town Afloat](https://thechosenvictor.itch.io/a-town-afloat)** and **[Oathnumber](https://thechosenvictor.itch.io/oathnumber)** run in the browser; **[Break the Host](https://thechosenvictor.itch.io/break-the-host)** is a free Unreal Engine action game for Windows.
- **[Dusk Stronghold](https://thechosenvictor.com/showcase/dusk-stronghold)** and **[Floating Village Kit](https://thechosenvictor.com/showcase/floating-village-kit)**. Modular 3D kits cut from two of those games, each with a free starter pack.

## Upstream work

[111 merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Avsolano9+-user%3Avsolano9&type=pullrequests) in 37 public repositories so far (December 2026). Mostly bug fixes and the tests that pin them. A few I like:

- [open-policy-agent/opa #8946](https://github.com/open-policy-agent/opa/pull/8946): `opa test --format json` results can be read back into structured errors.
- [goss-org/goss #1099](https://github.com/goss-org/goss/pull/1099): fixed a nil-pointer panic in `AndMatcher` that had been open for almost two years. Four more merged there: a warning and docs for empty matcher lists ([#1097](https://github.com/goss-org/goss/pull/1097), [#1096](https://github.com/goss-org/goss/pull/1096)), a serve-test race fix ([#1098](https://github.com/goss-org/goss/pull/1098)) and SSHFP integration coverage ([#1107](https://github.com/goss-org/goss/pull/1107)).
- [carvel-dev/ytt #1000](https://github.com/carvel-dev/ytt/pull/1000): files saved with a UTF-8 BOM now parse in YAML, Starlark and text templates; [#1017](https://github.com/carvel-dev/ytt/pull/1017) allows a comment after a value, map key or annotation arguments; [#1030](https://github.com/carvel-dev/ytt/pull/1030) makes `in` on an array fragment check the items, not the indexes.
- [mariadb-operator/mariadb-operator #1963](https://github.com/mariadb-operator/mariadb-operator/pull/1963): point-in-time recovery replays binlogs with `--binary-mode`.
- [ClickHouse/clickhouse-connect #995](https://github.com/ClickHouse/clickhouse-connect/pull/995): a failed Cython build now stops instead of silently installing the slow pure-Python fallback; [#1255](https://github.com/ClickHouse/clickhouse-connect/pull/1255) reads the insert response before closing it in the async client.
- [streamcoreai/streamcore-server](https://github.com/streamcoreai/streamcore-server/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged): 9 merged, mostly hardening the debug and pprof listener, from [its own mux](https://github.com/streamcoreai/streamcore-server/pull/66) to [a loopback check before it claims the port](https://github.com/streamcoreai/streamcore-server/pull/88).
- [lacs-project/sysknife](https://github.com/lacs-project/sysknife/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged): 9 merged across setup, audit, daemon and CI checks, including [setup that refuses an install the pin file does not name](https://github.com/lacs-project/sysknife/pull/290).
- [janosmiko/lfk #914](https://github.com/janosmiko/lfk/pull/914): every session-restored tab gets its remembered sort back.
- [dynamodb-toolbox #1260](https://github.com/dynamodb-toolbox/dynamodb-toolbox/pull/1260): `castAs<T>()` types survive `updateLink` callbacks.
- [jocosocial/swiftarr](https://github.com/jocosocial/swiftarr/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged): 14 merged, including [CI that now runs previously skipped tests](https://github.com/jocosocial/swiftarr/pull/568), among them database-backed auth and moderation regressions.
- [Ishannaik/warp](https://github.com/Ishannaik/warp/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged): 9 merged, including [a signal server that refuses malformed frames instead of dropping them](https://github.com/Ishannaik/warp/pull/209).
- [nodejs/doc-kit #933](https://github.com/nodejs/doc-kit/pull/933), [SUSE/connect-ng #429](https://github.com/SUSE/connect-ng/pull/429), [getsentry/MobileBuildMCP #456](https://github.com/getsentry/MobileBuildMCP/pull/456), and merged PRs in [sqlfmt](https://github.com/tconbeer/sqlfmt/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged) (3), [MacSai](https://github.com/iliyami/MacSai/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged) (3) and [MyIP](https://github.com/jason5ng32/MyIP/pulls?q=is%3Apr+author%3Avsolano9+is%3Amerged) (4).

[thechosenvictor.com](https://thechosenvictor.com/) · [itch.io](https://thechosenvictor.itch.io) · [YouTube](https://www.youtube.com/@TheChosenVictor) · [X](https://x.com/TheChosenVictor)
