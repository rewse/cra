# Live folder プラグインの上書き更新 設計

## 目的

今はプラグインを更新するのに、Settings → Extensions で Remove… してから新しい ZIP を Add Plugin… し直す必要がある。同じ `id` でより新しい版の ZIP を Add Plugin… したら、そのまま置き換わるようにする。crabrowser/cra Discussion #2663 で Victor が採用を決め、実装を依頼された。

## Victor が示した条件

- 同じ `id` でより新しい版なら置き換える。フォルダーと設定は残る。
- 新しい版が古い版より多くのアクセスを求めるなら、先に確認し直す。断れば古い版のまま動く。
- 同じ版や古い版は、黙って何かを置き換えない。
- 新しい ZIP が壊れていたら、古いプラグインはそのまま残る。
- 「更新かどうか」「同意の取り直しが要るか」の判断は CraCore に置き、テストを付ける。
- Check for updates ボタンと自動更新は入れない。

## 非ゴール

- 更新の確認、自動更新、更新元の固定。
- 組み込みプラグインの置き換え。

## 現状（2026-12-26 の main、1004edac9）

- `LiveFolderPluginStore.install` は同じ ID が入っていると「A plugin with this ID is already installed」で止まる。`describe` の実行とアイコンの確認は、インストール先に触る前に済む。
- 版は自由な文字列（`LiveFolderPluginManifest.version`）。
- 入れたプラグインのフォルダーは、作成時の `sessionOrigins`（manifest の値と、`sessionSetting` で入力したアドレスの origin）を `LiveFolderPluginConfiguration.sessionOrigins` に保存し、それにしか届かない（`allowedOrigins` は組み込み以外では保存値だけを返す）。作成時の計算は `LiveFolderManager.configuration(entry:settings:filters:state:)` にある。
- 同意のダイアログは `PluginsPane.add()` にあり、manifest の `sessionOrigins` と `sessionSetting` の有無を並べる。

## 設計

### 判断（CraCore）

`LiveFolderPluginInstallPlan`（新しいファイル `LiveFolderPluginInstallPlan.swift`）が、入れようとしている manifest と、同じ `id` の入っている manifest（無ければ nil）と、それが組み込みかどうかから、次のどれかを決める。

| 結果 | 条件 | アプリの動き |
|---|---|---|
| `install` | 同じ `id` が無い | 今と同じ同意ダイアログを出して入れる |
| `update(addedOrigins:)` | 入っている版より新しい | 更新のダイアログを出して置き換える。`addedOrigins` が空でなければ増えるサイトを並べる |
| `builtIn` | 同じ `id` が組み込み | 何もせず、組み込みは置き換えられないと伝える |
| `sameVersion` | 版が同じ | 何もせず、もう入っていると伝える |
| `olderVersion` | 入っている版のほうが新しい | 何もせず、新しい版が入っていると伝える。それでも入れ替えたいならプラグインを Remove… してから入れ直すよう添える（文面は下記） |
| `incomparable` | どちらかの版が比べられない形 | 何もせず、版を比べられないと伝える。それでも入れ替えたいならプラグインを Remove… してから入れ直すよう添える（文面は下記） |
| `setupChanged` | 新しい版で `sessionSetting` が付いた、またはキーが変わった | 何もせず、次の文面で伝える（下記） |

- 版は、数字を `.` でつないだ形（`1`、`1.2`、`1.2.10`）だけを比べる。足りない桁は 0 とみなすので `1.2` と `1.2.0` は同じ版。先頭の 0（`01`）、空の桁、数字以外は比べられない形とする。
- `addedOrigins` は、新しい manifest の `sessionOrigins` のうち古い manifest に無いもの（比べるのは `LiveFolderSessionOrigin` で正規化した値、表示は新しい manifest の書き方）。
- `sessionSetting` が無くなる更新は、権限が減るだけなので `update` に含める。
- `setupChanged` の文面: タイトル「Can’t update “<name>”」、本文「Version <version> sets up its folders differently, so your current “<name>” folders wouldn’t work with it. To use it, delete those folders, remove the plugin, add version <version>, and create the folders again.」。古い版はフォルダー作成時に何も聞かず、新しい版は入力を求めるので、今のフォルダーは新しい版で動かない。プラグインを入れ直しても今のフォルダーは古いまま残るので、フォルダーを消して作り直すところまで案内する。このダイアログは Add Plugin… と同じ Settings → Extensions で出るので、画面の場所は書かない。
- `olderVersion` の文面: 「Version <installed> of “<name>” is already installed, which is newer. To use version <version> instead, remove the plugin, then add this version.」
- `incomparable` の文面: 「Cra can’t tell whether version <version> of “<name>” is newer than the installed <installed>. To use it anyway, remove the plugin, then add this version.」
- 消すものは「the plugin」「those folders」と必ず名指しする。どちらを消すのか分からない書き方はしない。

### 既存のフォルダーの origin（CraCore）

`LiveFolderManager.configuration` の origin の計算を、CraCore の `LiveFolderPluginConfiguration.origins(for manifest:, settings:) throws -> [String]` に移す。新しいフォルダーの作成と更新の両方がこれを使う。

更新が終わったら、そのプラグインの全フォルダーの `sessionOrigins` を、新しい manifest と各フォルダーの `settings` から計算し直す。同意は「この版にこれらのサイトを許す」ことなので、増えたサイトは既存のフォルダーにも届き、消えたサイトは既存のフォルダーからも外れる。入力したアドレスの origin は残る。

### 置き換え（CraCore のファイル操作）

`LiveFolderPluginInstaller.replace(installed:with:in:)`（Foundation だけで書けるので CraCore に置き、一時ディレクトリでテストする）:

1. 新しい版を `.install-<UUID>` にコピーする。
2. 入っている版を `.replaced-<UUID>` に移す。
3. 新しい版を `<id>` に移す。失敗したら `.replaced-<UUID>` を `<id>` に戻して、エラーを投げる。
4. `.replaced-<UUID>` を消す。

新しい ZIP の確認（manifest、スクリプト、`describe`、アイコン）は今と同じく 1 より前に済ませるので、壊れた ZIP は入っている版に触らない。無効にしていたプラグインは無効のまま（無効の一覧は `id` で持っている）。

### ダイアログ（アプリ）

`PluginsPane.add()` が ZIP を読んだあと `LiveFolderPluginInstallPlan` を使う。

- 更新、権限が増えない: タイトル「Update “<name>” to <version>?」、本文「Its folders and settings stay.」、ボタン「Update Plugin」。
- 更新、権限が増える: 同じタイトルに、今の同意文と同じ形で増えるサイトだけを並べる本文。
- 何もしない結果: 今のエラー表示（ペインの赤い注記）に理由を出す。

### ドキュメント

`docs/live-folder-plugins.md` の Installing a package の節: 同じ `id` で新しい版の ZIP は置き換わる、権限が増えれば確認する、同じ版や古い版は置き換えない、を書く。

## アプローチ

1. **Add Plugin… を更新にも使う（採用）。** Victor の決定どおり。新しいボタンを足さない。
2. 各行に「Update…」ボタンを足して ZIP を選ばせる。入口が 2 つになり、Victor の案と違う。

## 実装者に任せること

- 型と関数の細かい名前、エラー文言の細部。
- テストを置くファイル（`LiveFolderPluginTests.swift` に足すか新しいファイルにするか）。
