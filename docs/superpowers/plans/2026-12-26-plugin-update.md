# Live folder プラグインの上書き更新 実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 同じ `id` の新しいプラグインを、保存済みの同意を越えて権限を与えず、失敗や終了から回復できる形で上書きする。

**Architecture:** CraCoreが、各フォルダーの保存済み `sessionOrigins` を基準に更新後のoriginと再同意の差分を決め、実効権限を保存済み同意と現manifestの共通部分へ制限する。ファイル置換は確定まで旧版を残し、アプリの更新ジャーナルが旧originを保存する。ロード、origin更新、sidebar.jsonの同期保存が終わる前に失敗または終了したら、旧版と旧originへ戻す。

**Tech Stack:** Swift、CraCore（Foundationのみ）、Swift Testing、AppKit/SwiftUI、シェルのSwiftハーネス。

**Spec:** `docs/superpowers/specs/2026-12-26-plugin-update-design.md`（ブランチ `plugin-update-docs`）

## Global Constraints

- 実装はPRブランチ `plugin-update` にcommitする。`docs/superpowers/` はPRブランチへ入れない。
- CraCoreはAppKit、SwiftUI、CraEngineをimportしない。
- 人が読む文は `L10n.tr("…")` を通す。
- 組み込みプラグインは置き換えない。無効にしていたプラグインは無効のままにする。
- インストールしたプラグインの実効権限は、保存済み `sessionOrigins` と現在のmanifestおよびsettingsから計算したoriginの共通部分を越えない。
- 置き換えと回復は `LiveFolderPluginStore.directory` の中だけで行う。
- 更新対象の全フォルダーを事前計算できなければ、ファイルに触る前に更新を拒否する。
- 更新中の失敗は旧版と旧originへ戻す。ロールバック失敗だけは回復用ファイルを残し、専用エラーで場所を伝える。
- 新しい製品コードは失敗するテストを先に実行してから書く。
- `scripts/l10n.py check`、`scripts/test.sh`、`scripts/coverage.py`（変更行70%、CraCore 85%）を通す。

## Review Focus

- ロード済みmanifestがA+Bでも、フォルダーの保存済み同意がAなら、A+Bの新版はBを確認画面へ出す。Task 7で固定する。
- 複数フォルダーの保存済み同意が異なる場合、どれかのフォルダーへ新しく付与するoriginを重複なくすべて表示する。Task 7で固定する。
- setup addressが欠けたフォルダーが1つでもあれば、置換前に更新を拒否し、古い権限を残したまま新版を動かさない。Task 7とTask 10で固定する。
- ファイルとsidebar.jsonの片方だけが新しくても、実効権限は新旧の共通部分を越えず、未完了ジャーナルから旧版と旧originへ戻る。Task 7、Task 8、Task 9で固定する。
- 確認後に旧パッケージ、ZIP、フォルダー設定、または保存済み同意が変わったら、置換前に止める。Task 10で固定する。

---

### Task 1: 更新の判断（完了済み・Task 7で置き換えるため再実行しない）

`86f10dcbc` までに初版を実装済みである。manifest同士だけで `addedOrigins` を決める部分はTask 7で置き換える。

### Task 2: フォルダーのorigin（完了済み・Task 7で置き換えるため再実行しない）

`c75abb887` までに初版を実装済みである。計算失敗をフォルダー単位で無視する挙動はTask 7で廃止する。

### Task 3: 入れ替えと巻き戻し（完了済み・Task 8で置き換えるため再実行しない）

`86f10dcbc` までに初版を実装済みである。1回で確定する `replace` はTask 8の開始・確定・ロールバック型へ置き換える。

### Task 4: ストアの更新（完了済み・Task 9とTask 10で置き換えるため再実行しない）

`097f05630` までに初版を実装済みである。ロード失敗と保存失敗を戻せない更新順序はTask 9とTask 10で置き換える。

### Task 5: Add Plugin…の分岐とドキュメント（完了済み・Task 10とTask 11で修正するため再実行しない）

`753269b35` までに初版を実装済みである。ダイアログは残し、確認値とエラー文をTask 10で修正する。

### Task 6: 初版の検証（完了済み・修正版はTask 11で再検証するため再実行しない）

初版の自動テスト、手動更新、サインイン済みフォルダーのタブ保持、多言語レイアウト確認まで完了している。修正版はTask 11の項目を追加して再検証する。

---

### Task 7: 保存済み同意を基準に更新を判断し、実効権限を狭い側へ倒す

**Files:**
- Modify: `Packages/CraCore/Sources/CraCore/LiveFolderPluginInstallPlan.swift`
- Modify: `Packages/CraCore/Sources/CraCore/LiveFolderPluginConfiguration.swift`
- Modify: `Packages/CraCore/Sources/CraCore/LiveFolderPluginPackage.swift`
- Modify: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallPlanTests.swift`
- Modify: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginSessionOriginsTests.swift`
- Modify: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginTests.swift`

**Interfaces:**
- Produces: `public struct LiveFolderPluginUpdate: Equatable, Sendable` with `addedOrigins: [String]`, `sessionOrigins: [UUID: [String]]`, `installedManifest: LiveFolderPluginManifest`, and `installingManifest: LiveFolderPluginManifest`.
- Changes: `LiveFolderPluginInstallPlan.update(addedOrigins:)` to `case update(LiveFolderPluginUpdate)` and adds `case folderSetupInvalid`.
- Changes: `LiveFolderPluginInstallPlan.init(installing:installed:installedIsBuiltIn:folders:)`, where `folders: [UUID: LiveFolderPluginConfiguration] = [:]`.
- Changes: `LiveFolderPluginConfiguration.allowedOrigins(_:bundled:) throws -> [String]`.
- Changes: `LiveFolderPluginPackage` to conform to `Equatable`; equality includes `directory`, `manifest`, and `script`.

- [ ] **Step 1: Write failing planner tests**

Add tests with these assertions. Use the existing manifest helper and fixed UUIDs.

```swift
@Test func asksForAnOriginMissingFromTheFoldersSavedConsent() throws {
    let id = UUID(uuidString: "00000000-0000-0000-0000-000000000001")!
    let old = manifest(version: "1", origins: ["https://a.example", "https://b.example"])
    let new = manifest(version: "2", origins: ["https://a.example", "https://b.example"])
    let folder = LiveFolderPluginConfiguration(id: "example", settings: [:], filters: [], sessionOrigins: ["https://a.example"])
    let plan = LiveFolderPluginInstallPlan(installing: new, installed: old, installedIsBuiltIn: false, folders: [id: folder])
    #expect(plan == .update(LiveFolderPluginUpdate(addedOrigins: ["https://b.example"], sessionOrigins: [id: ["https://a.example", "https://b.example"]], installedManifest: old, installingManifest: new)))
}

@Test func combinesWhatEachFolderHasNotAccepted() throws {
    let first = UUID(uuidString: "00000000-0000-0000-0000-000000000001")!
    let second = UUID(uuidString: "00000000-0000-0000-0000-000000000002")!
    let old = manifest(version: "1", origins: ["https://a.example", "https://b.example"])
    let new = manifest(version: "2", origins: ["https://a.example", "https://b.example", "https://c.example"])
    let folders = [
        first: LiveFolderPluginConfiguration(id: "example", settings: [:], filters: [], sessionOrigins: ["https://a.example"]),
        second: LiveFolderPluginConfiguration(id: "example", settings: [:], filters: [], sessionOrigins: ["https://b.example"]),
    ]
    let plan = LiveFolderPluginInstallPlan(installing: new, installed: old, installedIsBuiltIn: false, folders: folders)
    let expected = ["https://a.example", "https://b.example", "https://c.example"]
    #expect(plan == .update(LiveFolderPluginUpdate(addedOrigins: expected, sessionOrigins: [first: expected, second: expected], installedManifest: old, installingManifest: new)))
}

@Test func listsTypedOriginsAfterManifestOriginsInStableOrder() throws {
    let first = UUID(uuidString: "00000000-0000-0000-0000-000000000001")!
    let second = UUID(uuidString: "00000000-0000-0000-0000-000000000002")!
    let old = manifest(version: "1", setting: "server")
    let new = manifest(version: "2", origins: ["https://api.example"], setting: "server")
    let folders = [
        first: LiveFolderPluginConfiguration(id: "example", settings: ["server": "https://z.example/path"], filters: [], sessionOrigins: []),
        second: LiveFolderPluginConfiguration(id: "example", settings: ["server": "https://a.example/path"], filters: [], sessionOrigins: []),
    ]
    let plan = LiveFolderPluginInstallPlan(installing: new, installed: old, installedIsBuiltIn: false, folders: folders)
    guard case .update(let update) = plan else { return Issue.record("Expected update") }
    #expect(update.addedOrigins == ["https://api.example", "https://a.example", "https://z.example"])
}

@Test func refusesTheWholeUpdateWhenOneFolderSetupIsInvalid() throws {
    let valid = UUID(uuidString: "00000000-0000-0000-0000-000000000001")!
    let broken = UUID(uuidString: "00000000-0000-0000-0000-000000000002")!
    let old = manifest(version: "1", setting: "server")
    let new = manifest(version: "2", setting: "server")
    let folders = [
        valid: LiveFolderPluginConfiguration(id: "example", settings: ["server": "https://a.example/path"], filters: [], sessionOrigins: ["https://a.example"]),
        broken: LiveFolderPluginConfiguration(id: "example", settings: [:], filters: [], sessionOrigins: ["https://b.example"]),
    ]
    let plan = LiveFolderPluginInstallPlan(installing: new, installed: old, installedIsBuiltIn: false, folders: folders)
    #expect(plan == .folderSetupInvalid)
}
```

- [ ] **Step 2: Run the planner tests and verify RED**

Run: `swift test --package-path Packages/CraCore --filter LiveFolderPluginInstallPlanTests`

Expected: compile failure because `LiveFolderPluginUpdate`, `folderSetupInvalid`, and the `folders:` initializer do not exist.

- [ ] **Step 3: Implement the planner types and folder-based calculation**

For every matching folder, call `LiveFolderPluginConfiguration.origins(for:settings:)`; if any call throws, return `.folderSetupInvalid`. Compute each target map before returning `.update`. Compute `addedOrigins` against each folder's normalized saved `sessionOrigins`; emit manifest origins in manifest order, then normalized `sessionSetting` origins in lexical order, with duplicates removed. With no matching folders, compare new and installed manifest origins as before.

- [ ] **Step 4: Run the planner tests and verify GREEN**

Run: `swift test --package-path Packages/CraCore --filter LiveFolderPluginInstallPlanTests`

Expected: PASS.

- [ ] **Step 5: Write failing effective-permission tests**

```swift
@Test func anInstalledPluginGetsOnlyOriginsInBothTheReceiptAndCurrentSetup() throws {
    let manifest = manifest(version: "2", origins: ["https://kept.example", "https://new.example"])
    let folder = LiveFolderPluginConfiguration(id: "example", settings: [:], filters: [], sessionOrigins: ["https://old.example", "https://kept.example"])
    #expect(try folder.allowedOrigins(manifest, bundled: false) == ["https://kept.example"])
}

@Test func anInstalledPluginWithBrokenSetupGetsNoOrigins() throws {
    let manifest = manifest(version: "2", origins: [], setting: "server")
    let folder = LiveFolderPluginConfiguration(id: "example", settings: [:], filters: [], sessionOrigins: ["https://old.example"])
    #expect(throws: LiveFolderPluginError.invalidManifest("Missing session address")) {
        try folder.allowedOrigins(manifest, bundled: false)
    }
}
```

Keep the existing bundled-plugin assertions unchanged except for `try`.

- [ ] **Step 6: Run the effective-permission tests and verify RED**

Run: `swift test --package-path Packages/CraCore --filter LiveFolderPluginTests`

Expected: the non-bundled intersection assertion fails because current code returns the whole saved list.

- [ ] **Step 7: Implement fail-closed effective permissions and package equality**

For a non-bundled plugin, calculate current origins from manifest and settings, normalize them, then preserve only saved `sessionOrigins` present in that normalized set. For a bundled plugin, retain the existing additive behavior. Add synthesized `Equatable` conformance to `LiveFolderPluginPackage`.

- [ ] **Step 8: Run all Task 7 tests**

Run: `swift test --package-path Packages/CraCore --filter 'LiveFolderPlugin(InstallPlan|SessionOrigins|Tests)'`

Expected: PASS.

- [ ] **Step 9: Commit Task 7**

```bash
git add Packages/CraCore/Sources/CraCore/LiveFolderPluginInstallPlan.swift Packages/CraCore/Sources/CraCore/LiveFolderPluginConfiguration.swift Packages/CraCore/Sources/CraCore/LiveFolderPluginPackage.swift Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallPlanTests.swift Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginSessionOriginsTests.swift Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginTests.swift
git commit -m "Live folder plugins: base updates on saved consent"
```

### Task 8: ファイル置換を開始・確定・回復へ分ける

**Files:**
- Modify: `Packages/CraCore/Sources/CraCore/LiveFolderPluginInstaller.swift`
- Modify: `Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallerTests.swift`

**Interfaces:**
- Produces: `public final class LiveFolderPluginReplacement` with `installed: URL`, `backup: URL`, `marker: URL`, `func commit()`, and `func rollback() throws`.
- Produces: `LiveFolderPluginInstaller.beginReplacing(installed:with:move:) throws -> LiveFolderPluginReplacement`.
- Produces: `LiveFolderPluginInstaller.rollbackPending(installed:) throws`, which reads the marker for that installed path and restores its backup.
- Produces: `LiveFolderPluginInstaller.recover(in:) throws`, which removes abandoned staging copies, restores a backup when the installed directory is absent, and removes a backup when the installed directory exists and no app journal remains.
- Produces: `LiveFolderPluginReplacementError.rollbackFailed(primary:recovery:backup:)`, a `LocalizedError` whose description names `backup.path`.
- Removes: the one-shot `replace(installed:with:move:)` API after callers move to the new API.

- [ ] **Step 1: Write failing replacement-lifetime tests**

```swift
@Test func keepsTheOldCopyUntilCommit() throws {
    let replacement = try LiveFolderPluginInstaller.beginReplacing(installed: installed, with: source)
    #expect(try contents(installed) == "new")
    #expect(try contents(replacement.backup) == "old")
    replacement.commit()
    #expect(!FileManager.default.fileExists(atPath: replacement.backup.path))
    #expect(!FileManager.default.fileExists(atPath: replacement.marker.path))
}

@Test func rollbackRestoresTheOldCopy() throws {
    let replacement = try LiveFolderPluginInstaller.beginReplacing(installed: installed, with: source)
    try replacement.rollback()
    #expect(try contents(installed) == "old")
    #expect(leftovers(in: parent).isEmpty)
}
```

- [ ] **Step 2: Run replacement tests and verify RED**

Run: `swift test --package-path Packages/CraCore --filter LiveFolderPluginInstallerTests`

Expected: compile failure because `beginReplacing` and `LiveFolderPluginReplacement` do not exist.

- [ ] **Step 3: Implement begin, commit, rollback, and the atomic marker**

Write the recovery marker before moving the old directory. Keep the backup and marker after a successful begin. `commit()` removes the backup and marker. `rollback()` removes the new installed directory, restores the backup, and removes the marker. A rollback failure throws both errors and leaves the backup and marker.

- [ ] **Step 4: Run replacement tests and verify GREEN**

Run the command from Step 2. Expected: PASS.

- [ ] **Step 5: Write failing crash-recovery tests**

Add tests for these real filesystem states:

```swift
@Test func recoveryRestoresABackupWhenInstalledIsAbsent() throws {
    let replacement = try LiveFolderPluginInstaller.beginReplacing(installed: installed, with: source)
    try FileManager.default.removeItem(at: installed)
    try LiveFolderPluginInstaller.rollbackPending(installed: replacement.installed)
    #expect(try contents(installed) == "old")
    #expect(leftovers(in: parent).isEmpty)
}

@Test func recoveryCommitsWhenInstalledAndBackupBothExist() throws {
    _ = try LiveFolderPluginInstaller.beginReplacing(installed: installed, with: source)
    try LiveFolderPluginInstaller.recover(in: parent)
    #expect(try contents(installed) == "new")
    #expect(leftovers(in: parent).isEmpty)
}

@Test func recoveryRemovesAnAbandonedStagingCopy() throws {
    let replacement = try LiveFolderPluginInstaller.beginReplacing(installed: installed, with: source)
    try replacement.rollback()
    try FileManager.default.createDirectory(at: parent.appendingPathComponent(".install-abandoned"), withIntermediateDirectories: false)
    try LiveFolderPluginInstaller.recover(in: parent)
    #expect(try contents(installed) == "old")
    #expect(leftovers(in: parent).isEmpty)
}

@Test func rollbackFailureReportsTheBackup() throws {
    var movesToInstalled = 0
    let replacement = try LiveFolderPluginInstaller.beginReplacing(installed: installed, with: source, move: { from, to in
        if to == installed {
            movesToInstalled += 1
            if movesToInstalled == 2 { throw CocoaError(.fileWriteUnknown) }
        }
        try FileManager.default.moveItem(at: from, to: to)
    })
    do {
        try replacement.rollback()
        Issue.record("Expected rollback to fail")
    } catch let error as LiveFolderPluginReplacementError {
        #expect(error.backup == replacement.backup)
        #expect(error.errorDescription?.contains(replacement.backup.path) == true)
        #expect(FileManager.default.fileExists(atPath: replacement.backup.path))
    }
}
```

- [ ] **Step 6: Run recovery tests and verify RED**

Run the command from Step 2. Expected: compile failure because `recover(in:)` and `rollbackFailed` do not exist.

- [ ] **Step 7: Implement recovery and rollback error reporting**

The marker records installed, staged, and backup basenames. Reject marker paths that escape its parent. Process each marker independently and leave it in place when recovery fails.

- [ ] **Step 8: Run all installer tests**

Run the command from Step 2. Expected: PASS.

- [ ] **Step 9: Commit Task 8**

```bash
git add Packages/CraCore/Sources/CraCore/LiveFolderPluginInstaller.swift Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallerTests.swift
git commit -m "Live folder plugins: keep updates recoverable until commit"
```

### Task 9: 更新ジャーナルとオーケストレーター

**Files:**
- Create: `Sources/Cra/Services/LiveFolderPluginUpdate.swift`
- Create: `Tests/LiveFolderPluginUpdateTests.swift`
- Create: `scripts/test-plugin-update.sh`
- Modify: `scripts/test.sh`

**Interfaces:**
- Produces: `struct LiveFolderPluginUpdateJournal: Codable, Equatable` with `pluginID: String`, `installedDirectory: URL`, and `oldSessionOrigins: [UUID: [String]]`.
- Produces: `final class LiveFolderPluginUpdateOperation` with `typealias Origins = [UUID: [String]]`, `typealias ApplyOrigins = (Origins) -> Void`, `typealias BeginReplacement = (URL, URL) throws -> LiveFolderPluginReplacement`, `typealias Load = () async throws -> Void`, `typealias SaveOrigins = () throws -> Void`, and `typealias ReadOrigins = () -> Origins`.
- Produces initializer: `init(pluginID: String, installed: URL, source: URL, journalURL: URL, readOrigins: @escaping ReadOrigins, applyOrigins: @escaping ApplyOrigins, saveOrigins: @escaping SaveOrigins, loadNew: @escaping Load, loadOld: @escaping Load, beginReplacement: @escaping BeginReplacement = { try LiveFolderPluginInstaller.beginReplacing(installed: $0, with: $1) })`.
- Produces: `func run(newOrigins: Origins) async throws` and `func recoverIfNeeded() async throws`.
- The `beginReplacement` parameter exists only to force rollback failures in the production orchestration test; normal callers use the real installer default.
- The journal is written atomically before replacement begins. It is removed synchronously only after the new package loads and new origins are synchronously saved. Removing it is the commit point.

- [ ] **Step 1: Create the harness and write the failing successful-update test**

`scripts/test-plugin-update.sh` compiles CraCore, `Sources/Cra/Services/LiveFolderPluginUpdate.swift`, and `Tests/LiveFolderPluginUpdateTests.swift` into a temporary binary. Define a `Fixture` that creates `installed/main.js` containing `old`, `source/main.js` containing `new`, `origins.json` containing the old map, and an operation whose read/apply/save closures use that real JSON file. It exposes `installedContents`, `persistedOrigins`, `leftovers`, and flags that make `loadNew` or `saveOrigins` throw.

```swift
func successfulUpdateCommitsFilesAndOrigins() async throws {
    let fixture = try Fixture(oldOrigins: [fixtureFolder: ["https://a.example"]])
    let newOrigins = [fixtureFolder: ["https://a.example", "https://b.example"]]
    try await fixture.operation.run(newOrigins: newOrigins)
    expectEqual(try fixture.installedContents(), "new")
    expectEqual(try fixture.persistedOrigins(), newOrigins)
    expect(fixture.leftovers().isEmpty)
    expect(!FileManager.default.fileExists(atPath: fixture.journalURL.path))
}
```

- [ ] **Step 2: Run the harness and verify RED**

Run: `scripts/test-plugin-update.sh`

Expected: compile failure because `LiveFolderPluginUpdateOperation` does not exist.

- [ ] **Step 3: Implement the successful orchestration path**

The production file imports Foundation and CraCore only. The operation writes the journal, begins replacement, loads the expected package, applies and saves new origins, removes the journal, and commits the replacement in that order.

- [ ] **Step 4: Run the harness and verify GREEN**

Run the command from Step 2. Expected: the successful-update test passes.

- [ ] **Step 5: Write failing rollback and recovery tests**

Add one test per behavior:

```swift
func loadFailureRestoresFilesAndOrigins() async throws {
    let fixture = try Fixture(oldOrigins: oldOrigins)
    fixture.failLoadNew = true
    await expectThrows { try await fixture.operation.run(newOrigins: newOrigins) }
    expectEqual(try fixture.installedContents(), "old")
    expectEqual(try fixture.persistedOrigins(), oldOrigins)
    expect(fixture.leftovers().isEmpty)
}

func saveFailureRestoresFilesAndOrigins() async throws {
    let fixture = try Fixture(oldOrigins: oldOrigins)
    fixture.failNextSave = true
    await expectThrows { try await fixture.operation.run(newOrigins: newOrigins) }
    expectEqual(try fixture.installedContents(), "old")
    expectEqual(try fixture.persistedOrigins(), oldOrigins)
    expect(fixture.leftovers().isEmpty)
}

func rollbackFailureKeepsRecoveryFilesAndNamesTheirLocation() async throws {
    let fixture = try Fixture(oldOrigins: oldOrigins, failRollback: true)
    let error = await expectError { try await fixture.operation.run(newOrigins: newOrigins) }
    expect(error.localizedDescription.contains(fixture.pluginRoot.path))
    expect(fixture.leftovers().contains { $0.hasPrefix(".replaced-") })
    expect(FileManager.default.fileExists(atPath: fixture.journalURL.path))
}

func aJournalLeftBeforeCommitRestoresFilesAndOrigins() async throws {
    let fixture = try Fixture.interruptedAfterReplacement(oldOrigins: oldOrigins, newOrigins: newOrigins)
    try await fixture.operation.recoverIfNeeded()
    expectEqual(try fixture.installedContents(), "old")
    expectEqual(try fixture.persistedOrigins(), oldOrigins)
    expect(fixture.leftovers().isEmpty)
}

func aMarkerLeftAfterJournalRemovalCommitsTheNewFiles() async throws {
    let fixture = try Fixture.interruptedAfterJournalRemoval(oldOrigins: oldOrigins, newOrigins: newOrigins)
    try await fixture.operation.recoverIfNeeded()
    expectEqual(try fixture.installedContents(), "new")
    expectEqual(try fixture.persistedOrigins(), newOrigins)
    expect(fixture.leftovers().isEmpty)
}
```

Each test asserts file contents, persisted origins, and exact presence or absence of journal, backup, and marker.

- [ ] **Step 6: Run the harness and verify RED**

Run the command from Step 2. Expected: at least the load-failure test leaves the new plugin or journal behind because rollback and recovery are not implemented.

- [ ] **Step 7: Implement rollback and journal recovery**

On failure, restore origins in memory, save them synchronously, roll back files, and reload the old package. Preserve both the primary and recovery errors. `recoverIfNeeded()` reads the journal, rolls files back, restores and saves old origins, removes the journal, then loads the old package. Without a journal, call `LiveFolderPluginInstaller.recover(in:)` to finish cleanup after the commit point.

- [ ] **Step 8: Run the harness and add it to the suite**

Run: `scripts/test-plugin-update.sh && scripts/test.sh`

Expected: PASS, and `scripts/test.sh` invokes the new harness once.

- [ ] **Step 9: Commit Task 9**

```bash
git add Sources/Cra/Services/LiveFolderPluginUpdate.swift Tests/LiveFolderPluginUpdateTests.swift scripts/test-plugin-update.sh scripts/test.sh
git commit -m "Live folder plugins: recover interrupted updates"
```

### Task 10: ストアとダイアログを安全な更新経路へ接続する

**Files:**
- Modify: `Sources/Cra/Services/LiveFolderPluginUpdate.swift`
- Modify: `Sources/Cra/Services/LiveFolderPluginStore.swift`
- Modify: `Sources/Cra/Services/SidebarStore.swift`
- Modify: `Sources/Cra/UI/Settings/PluginsPane.swift`
- Modify: `Tests/LiveFolderPluginUpdateTests.swift`

**Interfaces:**
- Produces in `LiveFolderPluginUpdate.swift`: `struct LiveFolderPluginInstallConfirmation: Equatable` with `decision: LiveFolderPluginInstallPlan`, `installing: LiveFolderPluginPackage`, and `installed: LiveFolderPluginPackage?`.
- Changes: `LiveFolderPluginStore.plan(for:) throws -> LiveFolderPluginInstallConfirmation`.
- Changes: `LiveFolderPluginStore.update(_:confirmed:)` to accept `LiveFolderPluginInstallConfirmation`.
- Produces: `SidebarStore.saveSidebarNow() -> Bool`, which calls `sidebarFile.saveNow(document)` and reports failure.
- Produces: a store method that returns every plugin folder's current configuration and applies a complete `[UUID: [String]]` origin map without changing settings, filters, snapshots, or tabs.

- [ ] **Step 1: Write failing confirmation-identity tests**

Extend the harness around the production confirmation type and replanning function.

```swift
func changingTheInstalledScriptAfterConfirmationRefusesBeforeReplacement() throws {
    let fixture = try StoreFixture()
    let confirmation = try fixture.confirmation()
    try fixture.writeInstalledScript("changed")
    expectThrows { try fixture.reconfirm(confirmation) }
    expectEqual(try fixture.installedContents(), "changed")
    expectEqual(fixture.currentOrigins, fixture.oldOrigins)
    expect(!FileManager.default.fileExists(atPath: fixture.journalURL.path))
}

func changingTheIncomingScriptAfterConfirmationRefusesBeforeReplacement() throws {
    let fixture = try StoreFixture()
    let confirmation = try fixture.confirmation()
    try fixture.writeIncomingScript("changed")
    expectThrows { try fixture.reconfirm(confirmation) }
    expectEqual(try fixture.installedContents(), "old")
    expect(!FileManager.default.fileExists(atPath: fixture.journalURL.path))
}

func changingFolderSettingsAfterConfirmationRefusesBeforeReplacement() throws {
    let fixture = try StoreFixture()
    let confirmation = try fixture.confirmation()
    fixture.settings[fixtureFolder] = ["server": "https://changed.example"]
    expectThrows { try fixture.reconfirm(confirmation) }
    expectEqual(try fixture.installedContents(), "old")
    expect(!FileManager.default.fileExists(atPath: fixture.journalURL.path))
}

func changingSavedConsentAfterConfirmationRefusesBeforeReplacement() throws {
    let fixture = try StoreFixture()
    let confirmation = try fixture.confirmation()
    fixture.currentOrigins[fixtureFolder] = ["https://changed.example"]
    expectThrows { try fixture.reconfirm(confirmation) }
    expectEqual(try fixture.installedContents(), "old")
    expect(!FileManager.default.fileExists(atPath: fixture.journalURL.path))
}
```

Each assertion verifies that the installed `main.js`, sidebar origins, and journal remain untouched.

- [ ] **Step 2: Run the harness and verify RED**

Run: `scripts/test-plugin-update.sh`

Expected: compile failure because `LiveFolderPluginInstallConfirmation` does not exist.

- [ ] **Step 3: Implement confirmation values and fresh replanning**

`plan(for:)` collects current folders from `SidebarStore`, calls the CraCore planner, and keeps the new and installed packages. `update` reads both package directories again, rebuilds the confirmation from current folders, and compares the whole value before writing a journal or moving files.

- [ ] **Step 4: Run the confirmation tests and verify GREEN**

Run the command from Step 2. Expected: PASS.

- [ ] **Step 5: Write failing store-orchestration tests**

Add integration cases that use the production update operation and a SidebarStore-compatible test adapter:

```swift
func storeUpdatePreservesSettingsFiltersSnapshotsAndTabs() async throws {
    let fixture = try StoreFixture.withFolderAndTabs()
    let before = fixture.folderStateExceptOrigins
    try await fixture.update()
    expectEqual(fixture.folderStateExceptOrigins, before)
    expectEqual(fixture.currentOrigins[fixtureFolder], fixture.expectedNewOrigins)
}

func storeUpdateRejectsOneMalformedFolderBeforeMovingFiles() async throws {
    let fixture = try StoreFixture.withMalformedSecondFolder()
    await expectThrows { try await fixture.update() }
    expectEqual(try fixture.installedContents(), "old")
    expectEqual(fixture.currentOrigins, fixture.oldOrigins)
    expect(!FileManager.default.fileExists(atPath: fixture.journalURL.path))
}

func disabledPluginStaysDisabledAfterUpdate() async throws {
    let fixture = try StoreFixture(disabled: true)
    try await fixture.update()
    expect(fixture.disabled)
    expectEqual(try fixture.installedContents(), "new")
}

func loadedPackageFailureRollsBackTheStoreState() async throws {
    let fixture = try StoreFixture(failLoadNew: true)
    await expectThrows { try await fixture.update() }
    expectEqual(try fixture.installedContents(), "old")
    expectEqual(fixture.currentOrigins, fixture.oldOrigins)
    expectEqual(try fixture.persistedOrigins(), fixture.oldOrigins)
}
```

- [ ] **Step 6: Run the store tests and verify RED**

Run: `scripts/test-plugin-update.sh`

Expected: the malformed-folder or loaded-package test fails against the current store sequence.

- [ ] **Step 7: Wire `LiveFolderPluginStore` to the operation and synchronous sidebar save**

Recover a pending journal before a normal package scan. During an active update, reload without running recovery. After loading the new package, require `packages` to contain the confirmed package and, when enabled, require `entries` to contain it. Apply the precomputed origin map, call `saveSidebarNow()`, then refresh stale folders only after commit.

- [ ] **Step 8: Localize every new user-visible error**

Pass these through `L10n.tr`: an update that is no longer valid, a changed confirmation, a non-user plugin, a malformed current folder, a load failure, a save failure, and a rollback failure. Add `folderSetupInvalid` refusal text from the spec to CraCore tests.

- [ ] **Step 9: Run focused app and localization tests**

Run: `scripts/test-plugin-update.sh && scripts/l10n.py check && scripts/test-store.sh`

Expected: PASS.

- [ ] **Step 10: Commit Task 10**

```bash
git add Sources/Cra/Services/LiveFolderPluginStore.swift Sources/Cra/Services/SidebarStore.swift Sources/Cra/UI/Settings/PluginsPane.swift Tests/LiveFolderPluginUpdateTests.swift Packages/CraCore/Sources/CraCore/LiveFolderPluginInstallPlan.swift Packages/CraCore/Tests/CraCoreTests/LiveFolderPluginInstallPlanTests.swift
git commit -m "Live folder plugins: update only as confirmed"
```

### Task 11: ドキュメント、負の対照、全体検証、手動確認

**Files:**
- Modify: `docs/live-folder-plugins.md`
- Modify: `docs/release-checklist.md`

- [ ] **Step 1: Update the public documentation and release checklist**

Keep the user-facing update description. Add manual checklist rows for a loaded-manifest/saved-consent mismatch, removal of an origin, one malformed setup folder, interruption recovery, and disabled-plugin retention. Do not document internal marker or journal filenames.

- [ ] **Step 2: Run focused tests against the fixed code**

Run: `swift test --package-path Packages/CraCore --filter 'LiveFolderPlugin' && scripts/test-plugin-update.sh`

Expected: PASS.

- [ ] **Step 3: Run the negative control**

In a temporary worktree at the parent commit before Tasks 7–10, copy only the new tests and harness, then run the same focused commands. Expected: the saved-consent, malformed-folder, transaction, and confirmation tests fail for the reasons named in their RED steps. Remove the temporary worktree afterward without changing `plugin-update`.

- [ ] **Step 4: Run the complete automated validation**

Run: `scripts/l10n.py check && scripts/test.sh && scripts/coverage.py`

Expected: all tests pass; changed-line coverage is at least70% and CraCore coverage at least85%.

- [ ] **Step 5: Build and run the manual update matrix**

Use a temporary `CRA_DATA_DIR`. Verify: normal update; added origin shown and added; removed origin removed; saved-consent drift still prompts; Cancel leaves old state; malformed setup refuses before replacement; same/older/incomparable versions refuse; missing `main.js` leaves old version; disabled plugin stays disabled; tabs keep the same IDs after update and refresh.

- [ ] **Step 6: Verify interrupted-update recovery**

Use the harness-supported pause point after file replacement and before sidebar commit, terminate the test Cra, relaunch, and verify that the old package and old origins are restored before the plugin runs. Repeat at the pause point after journal deletion and verify that the new package and new origins remain while the old backup is removed.

- [ ] **Step 7: Recheck the long-language layouts**

Temporarily add the same French and Russian test translations, verify the update dialog and longest refusal fit, then revert `resources/l10n` and rebuild the English-only app.

- [ ] **Step 8: Commit Task 11**

```bash
git add docs/live-folder-plugins.md docs/release-checklist.md
git commit -m "Live folder plugins: document recoverable updates"
```

### Task 12: 最終レビューとPR（ユーザー承認までpushしない）

- [ ] **Step 1: Run a fresh whole-branch review against `origin/main`**

The reviewer must recheck the two permission findings, crash/rollback behavior, confirmation identity, localization, and production-path tests. Fix every Critical and Important finding through the plan's review loop.

- [ ] **Step 2: Confirm the worktree is clean and list exact verification evidence**

Run: `git status --short` and the final focused/full test commands from Task 11. Expected: no tracked changes and all required checks pass.

- [ ] **Step 3: Ask for approval before push and PR creation**

Do not push or open the PR until the user approves. The PR excludes `docs/superpowers/`, links Discussion #2663, names manual checks, asks #240 maintainers to translate the new strings, and states that French and Russian long-layout checks passed.

### Task 13: 残った2件（ディレクトリ名とIDの不一致、古いサインイン表示）

Task 12 の最終レビュー後、後回しにした項目のうち2件をここで直す。設定同期による権限の縮小、`move` seam、rollback 中の staging 削除失敗は直さず、PR 本文に書く。Task 12 の Step 2 と Step 3（検証と PR 前の確認）は、このタスクのあとにもう一度行う。

**Files:**
- Modify: `Sources/Cra/Services/SidebarStore.swift`（`applyLiveFolderPluginSessionOrigins`）
- Modify: `Tests/StoreTests.swift`
- Modify: `Tests/LiveFolderPluginUpdateTests.swift`

**Interfaces:**
- Changes: `SidebarStore.applyLiveFolderPluginSessionOrigins(_ origins: [UUID: [String]])` は、対象フォルダーの `plugin?.sessionOrigins` を書き換えるとき、同時に `plugin?.signIn` を nil にする。`settings`、`filters`、`state`、`snapshot`、タブには触れない。`signIn` はプラグインの `signIn` メソッドの答えのキャッシュで、nil なら次の refresh で `LiveFolderPluginConfiguration.readsSignIn(force:)` が true になり、インストール済みの版に聞き直す。rollback と起動時回復も同じメソッドで旧 origin を戻すので、そのときも `signIn` は消える。次の refresh で旧版に聞き直すだけなので安全である。この理由をメソッドの doc comment に現在形で書く。
- Changes: `StoreFixture.make(...)` に `installedDirectoryName: String = "example.plugin"` を足す。インストール済みパッケージをこの名前のディレクトリに書く。manifest の `id` は `example.plugin` のまま。

- [ ] **Step 1: サインインのキャッシュを消すテストを書く**

`Tests/StoreTests.swift` に足し、`main()` のテスト一覧に登録する。

```swift
@MainActor
private static func pluginUpdateForgetsCachedSignIn() {
    let store = AppComposition(clock: ManualScheduler()).store
    var configuration = LiveFolderPluginConfiguration(id: "custom.tasks", settings: ["server": "https://a.test"], filters: ["mine"],
                                                      state: ["cursor": "v1"], sessionOrigins: ["https://a.test"])
    configuration.signIn = LiveFolderPluginSnapshot.Action(title: "Sign in to old", url: "https://a.test/old-login")
    guard let folder = store.createPluginFolder(configuration, title: "Tasks", inSpace: store.focusedSpaceID) else {
        return expect(false, "a plugin folder is created")
    }
    store.applyLiveFolderPluginSessionOrigins([folder.id: ["https://a.test", "https://b.test"]])
    let plugin = store.item(folder.id)?.liveFolder?.plugin
    expect(plugin?.sessionOrigins == ["https://a.test", "https://b.test"], "an update saves the new sites")
    expect(plugin?.signIn == nil, "an update forgets the old version's sign-in link, so the next refresh asks the new version")
    expect(plugin?.settings == configuration.settings, "an update keeps the folder's settings")
    expect(plugin?.filters == configuration.filters, "an update keeps the folder's filters")
    expect(plugin?.state == configuration.state, "an update keeps the folder's state")
}
```

`LiveFolderPluginSnapshot.Action` の初期化子が違えば、既存の初期化子に合わせる。assertion は変えない。

- [ ] **Step 2: 失敗を確かめる**

Run: `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer scripts/test-store.sh`
Expected: FAIL。`an update forgets the old version's sign-in link` だけが失敗し、ほかの4つは通る。

- [ ] **Step 3: `applyLiveFolderPluginSessionOrigins` で `signIn` を消す**

`updateLiveFolder` に渡すクロージャで、`$0.plugin?.sessionOrigins = value` に続けて `$0.plugin?.signIn = nil` を書く。doc comment に理由を書く。

- [ ] **Step 4: 通ることを確かめる**

Run: `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer scripts/test-store.sh`
Expected: PASS。

- [ ] **Step 5: ディレクトリ名が ID と違うプラグインの更新テストを書く**

`Tests/LiveFolderPluginUpdateTests.swift` に足し、ハーネスの全体一覧と個別実行名 `store-updates-the-loaded-directory` に登録する。

```swift
private static func storeUpdatesTheDirectoryThePluginWasLoadedFrom() async throws {
    let fixture = try await StoreFixture.make(installedDirectoryName: "example-plugin-renamed")
    try await fixture.update()
    expectEqual(try fixture.installedContents(), "new", "the loaded directory holds the new version")
    let pluginRoot = fixture.installed.deletingLastPathComponent()
    let byID = pluginRoot.appendingPathComponent("example.plugin")
    expect(!FileManager.default.fileExists(atPath: byID.path), "no second copy is made under the plugin's id")
    let leftovers = try FileManager.default.contentsOfDirectory(atPath: pluginRoot.path)
        .filter { $0.hasPrefix(".install-") || $0.hasPrefix(".replaced-") || $0.hasPrefix(".replacement-") }
    expectEqual(leftovers, [], "no working copies are left")
    expectEqual(fixture.sidebar.configurations[fixtureFolder]?.sessionOrigins, fixture.expectedNewOrigins, "the folder gets the new sites")
}
```

- [ ] **Step 6: 今のコードで通ることを確かめる**

Run: `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer scripts/test-plugin-update.sh store-updates-the-loaded-directory`
Expected: PASS。この挙動は `c576a2c88` ですでに直っているので、テストは最初から通る。

- [ ] **Step 7: 修正を一時的に戻して失敗を確かめる（負の対照）**

`LiveFolderPluginStore.update` で `LiveFolderPluginUpdateOperation` に渡す `installed:` を、一時的に `dependencies.userDirectory.appendingPathComponent(id, isDirectory: true)` に変え、Step 6 のコマンドを実行する。
Expected: FAIL（ID 名のディレクトリが無いので置き換えが失敗し、更新がエラーになる）。
確かめたら `git checkout -- Sources/Cra/Services/LiveFolderPluginStore.swift` で戻し、Step 6 のコマンドが PASS に戻ること、`git diff` にこのファイルが出ないことを確かめる。

- [ ] **Step 8: 全体を確かめる**

Run: `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer scripts/test-plugin-update.sh && DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer scripts/test-store.sh && DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer scripts/build.sh debug && git diff --check`
Expected: すべて exit 0。

- [ ] **Step 9: コミット**

```bash
git add Sources/Cra/Services/SidebarStore.swift Tests/StoreTests.swift
git commit -m "fix: ask an updated live folder plugin for its sign-in again"
git add Tests/LiveFolderPluginUpdateTests.swift
git commit -m "test: update a plugin loaded from a directory not named after its id"
```
