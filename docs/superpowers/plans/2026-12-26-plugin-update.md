# Live folder プラグインの上書き更新 実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 同じ `id` でより新しい版の ZIP を Add Plugin… したらプラグインを置き換え、権限が増えるときは確認し直し、フォルダーと設定は残す。

**Architecture:** 判断（更新かどうか、権限が増えるか、断るときの文面）、既存フォルダーの origin の計算、ファイルの入れ替えと巻き戻しを CraCore に置き、Swift Testing の表で回すテストで固定する。アプリ側（`LiveFolderPluginStore`、`PluginsPane`）はそれを呼んでダイアログを出し、更新後に各フォルダーの `sessionOrigins` を計算し直す。

**Tech Stack:** Swift、CraCore（Foundation のみ）、Swift Testing、AppKit/SwiftUI（`PluginsPane`）。

**Spec:** `docs/superpowers/specs/2026-12-26-plugin-update-design.md`（ブランチ `plugin-update-docs`）

## Global Constraints

- 実装は PR ブランチ `plugin-update`（`origin/main` 1004edac9 から）に commit する。`docs/superpowers/` は PR ブランチに入れない。
- CraCore は AppKit、SwiftUI、CraEngine を import しない（`scripts/lint.py` の `core-platform-import`）。
- 人が読む文は `L10n.tr("…")` を通す。文面は spec のとおり。
- 版の形: 数字を `.` でつないだもの。各桁は `0` か先頭が 0 でない数字の並び。足りない桁は 0。
- 組み込みプラグインは置き換えない。無効にしていたプラグインは無効のまま。
- 入れ替えは `LiveFolderPluginStore.directory`（`<data>/LiveFolderPlugins`）の中だけで行う。
- `scripts/test.sh` と `scripts/coverage.py`（変更行の 70 %、CraCore 85 %）が通ること。

## Review Focus

- `1.2` と `1.2.0`、`1.10` と `1.9` のように、文字列の比較と数の比較で答えが変わる版。Task 1 のテストで固定する。
- 新しい版のほうが `sessionOrigins` が少ない、または書き方だけ違う（`https://example.com` と `https://example.com:443`）場合に、増えたと数えないこと。Task 1 のテストで固定する。
- 入れ替えの途中（新しい版の移動）で失敗しても、`<id>` に古い版が戻り、`.replaced-*` が残らないこと。Task 3 のテストで固定する。
- 入力欄（`sessionSetting`）のあるフォルダーで origin を計算し直したとき、入力したアドレスの origin が消えないこと。Task 2 のテストで固定する。
- 断る結果で、ダイアログを出さずペインの注記に文面が出ること。Task 5 の手動確認で見る。

---

### Task 1: 更新の判断（CraCore）

**Files:**
- Create: `Packages/CraCore/Sources/CraCore/LiveFolderPluginInstallPlan.swift`
- Create: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallPlanTests.swift`

**Interfaces:**
- Produces:
  - `public enum LiveFolderPluginInstallPlan: Equatable { case install, update(addedOrigins: [String]), builtIn, sameVersion, olderVersion, incomparable, setupChanged }`
  - `public init(installing new: LiveFolderPluginManifest, installed: LiveFolderPluginManifest?, installedIsBuiltIn: Bool)`
  - `public static func compareVersions(_ a: String, _ b: String) -> ComparisonResult?`（比べられなければ nil）
  - `public func refusal(name: String, version: String, installedVersion: String) -> (title: String, message: String)?`（`builtIn`、`sameVersion`、`olderVersion`、`incomparable`、`setupChanged` で値、`install` と `update` で nil）

- [ ] **Step 1: 失敗するテストを書く**

manifest は `manifest(id:version:origins:setting:)` という小さなヘルパーで JSON から作る（既存の `LiveFolderPluginTests` と同じく `JSONDecoder` で `LiveFolderPluginManifest` を作る）。

```swift
@Test(arguments: [
    ("1", "1", ComparisonResult.orderedSame), ("1.2", "1.2.0", .orderedSame), ("1.10", "1.9", .orderedDescending),
    ("1.0.1", "1.1", .orderedAscending), ("2", "10", .orderedAscending), ("0.9.9", "1", .orderedAscending),
])
func comparesVersionsAsNumbers(a: String, b: String, expected: ComparisonResult) {
    #expect(LiveFolderPluginInstallPlan.compareVersions(a, b) == expected)
}

@Test(arguments: ["", "1.", ".1", "1..2", "01", "1.02", "1.0-beta", "v1", "1.a", " 1"])
func refusesToCompareOtherVersionForms(version: String) {
    #expect(LiveFolderPluginInstallPlan.compareVersions(version, "1") == nil)
    #expect(LiveFolderPluginInstallPlan.compareVersions("1", version) == nil)
}

@Test func plansEachCase() {
    let old = manifest(version: "1.0.0", origins: ["https://github.com"])
    #expect(LiveFolderPluginInstallPlan(installing: old, installed: nil, installedIsBuiltIn: false) == .install)
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "1.1.0", origins: ["https://github.com"]),
        installed: old, installedIsBuiltIn: false) == .update(addedOrigins: []))
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "1.1.0", origins: ["https://github.com:443", "https://api.github.com"]),
        installed: old, installedIsBuiltIn: false) == .update(addedOrigins: ["https://api.github.com"]))
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "1.1.0", origins: []),
        installed: old, installedIsBuiltIn: false) == .update(addedOrigins: []))
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "2"), installed: old, installedIsBuiltIn: true) == .builtIn)
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "1.0"), installed: old, installedIsBuiltIn: false) == .sameVersion)
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "0.9"), installed: old, installedIsBuiltIn: false) == .olderVersion)
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "1.1-beta"), installed: old, installedIsBuiltIn: false) == .incomparable)
}

@Test func treatsAnAddedOrRenamedSetupAsChanged() {
    let none = manifest(version: "1")
    let server = manifest(version: "1", setting: "server")
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "2", setting: "server"), installed: none, installedIsBuiltIn: false) == .setupChanged)
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "2", setting: "host"), installed: server, installedIsBuiltIn: false) == .setupChanged)
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "2", setting: "server"), installed: server, installedIsBuiltIn: false) == .update(addedOrigins: []))
    #expect(LiveFolderPluginInstallPlan(installing: manifest(version: "2"), installed: server, installedIsBuiltIn: false) == .update(addedOrigins: []))
}

@Test func refusalsSayWhatToDo() {
    let older = LiveFolderPluginInstallPlan.olderVersion.refusal(name: "GitHub Search", version: "1.0.0", installedVersion: "1.1.0")
    #expect(older?.message == "Version 1.1.0 of “GitHub Search” is already installed, which is newer. To use version 1.0.0 instead, remove the plugin, then add this version.")
    let incomparable = LiveFolderPluginInstallPlan.incomparable.refusal(name: "GitHub Search", version: "1.0-beta", installedVersion: "1.0.0")
    #expect(incomparable?.message == "Cra can’t tell whether version 1.0-beta of “GitHub Search” is newer than the installed 1.0.0. To use it anyway, remove the plugin, then add this version.")
    let setup = LiveFolderPluginInstallPlan.setupChanged.refusal(name: "GitHub Search", version: "1.1.0", installedVersion: "1.0.0")
    #expect(setup?.title == "Can’t update “GitHub Search”")
    #expect(setup?.message == "Version 1.1.0 sets up its folders differently, so your current “GitHub Search” folders wouldn’t work with it. To use it, delete those folders, remove the plugin, add version 1.1.0, and create the folders again.")
    #expect(LiveFolderPluginInstallPlan.sameVersion.refusal(name: "GitHub Search", version: "1.0.0", installedVersion: "1.0.0")?.message
        == "Version 1.0.0 of “GitHub Search” is already installed.")
    #expect(LiveFolderPluginInstallPlan.builtIn.refusal(name: "GitHub", version: "2", installedVersion: "1.0.1")?.message
        == "“GitHub” comes with Cra and can’t be replaced.")
    #expect(LiveFolderPluginInstallPlan.install.refusal(name: "X", version: "1", installedVersion: "1") == nil)
    #expect(LiveFolderPluginInstallPlan.update(addedOrigins: []).refusal(name: "X", version: "2", installedVersion: "1") == nil)
}
```

`sameVersion`、`builtIn`、`olderVersion`、`incomparable` のタイトルは「Can’t update “<name>”」で、`sameVersion` と `builtIn` の本文は上のとおり（spec に無い 2 つはこの計画で決める）。

- [ ] **Step 2: 失敗を確かめる**

Run: `swift test --package-path Packages/CraCore --filter LiveFolderPluginInstallPlanTests`
Expected: コンパイルエラー（`LiveFolderPluginInstallPlan` が無い）

- [ ] **Step 3: 実装する**

判断の順序: 同じ `id` が無ければ `install`、組み込みなら `builtIn`、版を比べられなければ `incomparable`、同じなら `sameVersion`、古ければ `olderVersion`、`sessionSetting` が付いた・変わったなら `setupChanged`、それ以外は `update`。`addedOrigins` は `LiveFolderSessionOrigin` で両側を正規化して差を取り、新しい manifest の書き方と順序で返す（正規化できない値は manifest の `validate()` が先に弾くので来ない）。`LiveFolderSessionOrigin` が `Hashable` なのでそのまま集合にできる。

- [ ] **Step 4: 通ることを確かめる** — 同じコマンドで PASS

- [ ] **Step 5: コミット** — `Live folder plugins: decide whether a ZIP updates the installed plugin`

### Task 2: フォルダーの origin（CraCore）

**Files:**
- Modify: `Packages/CraCore/Sources/CraCore/LiveFolderPluginConfiguration.swift`
- Modify: `Sources/Cra/Services/LiveFolderManager.swift`（`configuration(entry:settings:filters:state:)`）
- Test: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginTests.swift`

**Interfaces:**
- Produces: `public static func origins(for manifest: LiveFolderPluginManifest, settings: [String: String]) throws -> [String]`（`LiveFolderPluginConfiguration` の static）。今の `LiveFolderManager.configuration` の計算をそのまま移す: manifest の `sessionOrigins` に、`sessionSetting` があればその設定値の origin（user・password を拒み、path・query・fragment を外し、`LiveFolderSessionOrigin` で確かめる）を足す。値が無ければ `invalidManifest("Missing session address")`、origin にならなければ `invalidManifest("Invalid session address")`。

- [ ] **Step 1: 失敗するテストを書く**

```swift
@Test func folderOriginsComeFromTheManifestAndTheSetupAddress() throws {
    let plain = manifest(version: "1", origins: ["https://github.com", "https://api.github.com"])
    #expect(try LiveFolderPluginConfiguration.origins(for: plain, settings: [:]) == ["https://github.com", "https://api.github.com"])
    let jira = manifest(version: "1", origins: [], setting: "server")
    #expect(try LiveFolderPluginConfiguration.origins(for: jira, settings: ["server": "https://jira.example.com:8443/jira?x=1#y"])
        == ["https://jira.example.com:8443"])
    #expect(throws: LiveFolderPluginError.invalidManifest("Missing session address")) {
        try LiveFolderPluginConfiguration.origins(for: jira, settings: [:]) }
    #expect(throws: LiveFolderPluginError.invalidManifest("Missing session address")) {
        try LiveFolderPluginConfiguration.origins(for: jira, settings: ["server": "https://user:pw@jira.example.com"]) }
}
```

user・password 付きのアドレスは、今のコードと同じく `Missing session address` になる（`guard` が値の欠落と同じ枝で拒む）。挙動は変えない。

- [ ] **Step 2: 失敗を確かめる** — `swift test --package-path Packages/CraCore --filter folderOriginsComeFromTheManifestAndTheSetupAddress` → コンパイルエラー

- [ ] **Step 3: 実装し、`LiveFolderManager.configuration` がこれを呼ぶように変える**

- [ ] **Step 4: CraCore のテストと `bash scripts/test-store.sh` が通ることを確かめる**

- [ ] **Step 5: コミット** — `Live folder plugins: work out a folder's sites in CraCore`

### Task 3: 入れ替えと巻き戻し（CraCore）

**Files:**
- Create: `Packages/CraCore/Sources/CraCore/LiveFolderPluginInstaller.swift`
- Create: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallerTests.swift`

**Interfaces:**
- Produces: `public enum LiveFolderPluginInstaller { public static func replace(installed: URL, with source: URL, fileManager: FileManager = .default, move: (URL, URL) throws -> Void = { try FileManager.default.moveItem(at: $0, to: $1) }) throws }`。`installed` は `<dir>/<id>`、作業用の名前は同じ親に `.install-<UUID>` と `.replaced-<UUID>`。`move` は 3 回呼ばれる順（新しい版を作業用から本番へ、古い版を退避、巻き戻し）が決まっているので、テストはそこで失敗させる。

- [ ] **Step 1: 失敗するテストを書く**

一時ディレクトリに `old/<id>/main.js`（中身 `"old"`）と、新しい版のディレクトリ（中身 `"new"`）を作る。

```swift
@Test func replacesThePluginAndLeavesNoWorkingCopies() throws {
    try LiveFolderPluginInstaller.replace(installed: installed, with: source)
    #expect(try String(contentsOf: installed.appendingPathComponent("main.js")) == "new")
    #expect(try leftovers(in: installed.deletingLastPathComponent()) == [])   // no .install-* or .replaced-*
    #expect(FileManager.default.fileExists(atPath: source.path))             // the source is copied, not moved
}

@Test func keepsTheOldPluginWhenTheNewOneCannotBeMovedIn() throws {
    var calls = 0
    #expect(throws: (any Error).self) {
        try LiveFolderPluginInstaller.replace(installed: installed, with: source, move: { from, to in
            calls += 1
            if to == installed && from.lastPathComponent.hasPrefix(".install-") { throw CocoaError(.fileWriteUnknown) }
            try FileManager.default.moveItem(at: from, to: to)
        })
    }
    #expect(try String(contentsOf: installed.appendingPathComponent("main.js")) == "old")
    #expect(try leftovers(in: installed.deletingLastPathComponent()) == [])
}

@Test func keepsTheOldPluginWhenTheSourceIsMissing() throws {
    #expect(throws: (any Error).self) {
        try LiveFolderPluginInstaller.replace(installed: installed, with: source.appendingPathComponent("missing"))
    }
    #expect(try String(contentsOf: installed.appendingPathComponent("main.js")) == "old")
    #expect(try leftovers(in: installed.deletingLastPathComponent()) == [])
}
```

- [ ] **Step 2: 失敗を確かめる** — `swift test --package-path Packages/CraCore --filter LiveFolderPluginInstallerTests` → コンパイルエラー

- [ ] **Step 3: 実装する**（spec の 1〜4 の順。作業用ディレクトリは `defer` で消す。巻き戻しにも失敗したら、両方のエラーのうち最初のものを投げ、`.replaced-*` は残して消さない）

- [ ] **Step 4: 通ることを確かめる**

- [ ] **Step 5: コミット** — `Live folder plugins: replace an installed plugin, or put the old one back`

### Task 4: ストアの更新（アプリ）

**Files:**
- Modify: `Sources/Cra/Services/LiveFolderPluginStore.swift`

**Interfaces:**
- Consumes: Task 1〜3 の型。
- Produces: `func plan(for package: LiveFolderPluginPackage) -> LiveFolderPluginInstallPlan`（`packages` から同じ `id` を探し、`isBundled` を渡す）、`func update(_ directory: URL) async throws`。

- [ ] **Step 1: `install` の確認部分（manifest、`needsBundledPackage`、`describe`、アイコン）を `private func verify(_ package:) async throws` に切り出し、`install` と `update` で使う**

- [ ] **Step 2: `update` を書く**

`verify` → `plan(for:)` が `update` でなければ `invalidManifest` で止める（UI が先に止めるが、ストアも自分で確かめる）→ `LiveFolderPluginInstaller.replace(installed: Self.directory/<id>, with: directory)` → `reload()` → そのプラグインの全フォルダーについて `LiveFolderPluginConfiguration.origins(for: 新しい manifest, settings: フォルダーの settings)` で `sessionOrigins` を書き換える（`SidebarStore.updateLiveFolder`。計算に失敗したフォルダーは今の値のまま残して `cra.log` に書く）→ `LiveFolderManager.shared.refreshStale()`。

- [ ] **Step 3: `scripts/test.sh` が通ることを確かめる**

- [ ] **Step 4: コミット** — `Live folder plugins: update an installed plugin in place`

### Task 5: Add Plugin… の分岐（アプリ）とドキュメント

**Files:**
- Modify: `Sources/Cra/UI/Settings/PluginsPane.swift`、`docs/live-folder-plugins.md`

- [ ] **Step 1: `PluginsPane.add()` を分岐させる**

ZIP を読んだあと `registry.plan(for: package)` を見る。
- `install`: 今のまま。
- `update(addedOrigins:)`: タイトル「Update “<name>” to <version>?」、ボタン「Update Plugin」。`addedOrigins` が空なら本文「Its folders and settings stay.」、空でなければ今の同意文と同じ形で `addedOrigins` だけを並べ、最後に「Its folders and settings stay.」。承認で `registry.update`。
- それ以外: `refusal` の message を `error`（ペインの赤い注記）に入れ、ダイアログは出さない。

- [ ] **Step 2: `docs/live-folder-plugins.md` の Installing a package を直す**

「Duplicate IDs are rejected」の文を、同じ `id` で新しい版の ZIP は置き換わる（フォルダーと設定は残る、サイトが増えれば確認する、増えたサイトは既存のフォルダーにも届き消えたサイトは外れる）、同じ版・古い版・比べられない版は置き換えない、組み込みは置き換えない、に書き換える。

- [ ] **Step 3: `scripts/l10n.py check`、`scripts/test.sh`、`scripts/coverage.py` を実行して通ることを確かめる**

- [ ] **Step 4: 手で確かめる**

`scripts/build.sh` で作り、`CRA_DATA_DIR` を一時ディレクトリにして起動する。GitHub Search Live Folder の v1.0.0 を入れてフォルダーを 1 つ作り、次を確かめる。
1. `version` を 1.1.0 にした ZIP: 更新のダイアログ、フォルダーとタブが残る。
2. `sessionOrigins` に `https://api.github.com` を足した 1.2.0: 増えたサイトだけが並ぶ。Cancel で 1.1.0 のまま、承認でフォルダーの `sessionOrigins`（`sidebar.json`）に増える。
3. 1.0.0（古い版）、1.2.0（同じ版）、`1.3-beta`: ペインの注記に文面が出て、何も変わらない。
4. 壊れた ZIP（`main.js` の無い 1.3.0）: エラーが出て、1.2.0 のまま動く。

- [ ] **Step 5: コミット** — `Live folder plugins: update a plugin by adding its newer ZIP`

### Task 6: PR

- [ ] **Step 1: `origin/main` を取り込み、`scripts/test.sh` を通す**
- [ ] **Step 2: ユーザーの承認を得てから `fork` に push し、crabrowser/cra に PR を出す**（本文に Discussion #2663 へのリンク、手で確かめた内容、CLA の署名は bot に従う）
