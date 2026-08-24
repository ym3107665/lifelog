# lifelog.html 作業メモ

> `lifelog.html`（単一HTMLファイル、React + Babel(CDN) + Recharts、ビルドステップなし）の機能精査記録。
> 今後この app を編集・拡張する前に読む用のメモ。行番号は精査時点（2436行）のもの。

## 0. 全体構成

- 日本語UIの個人ライフログアプリ。タブ: ホーム / 日記 / 勉強 / タスク / メモ / 自省録 / リスト / 振返 / 設定
- データは全て `localStorage` に JSON 文字列として保存（`window.storage` ラッパー経由、実質同期処理を async に見せているだけ）
- CDN依存: Tailwind(JIT, 本番非推奨のライブコンパイル), React18, ReactDOM18, prop-types, Recharts 2.12.7, @babel/standalone
- **ビルドなし・オフライン不可**: 毎回ロード時に `@babel/standalone` が約2400行のJSXをブラウザ上で再トランスパイルしている。unpkg.com が落ちると起動不能。
- LLM/AI API呼び出しは一切なし。以前あった「アプリ内AIレポート生成」機能は削除済み（`lifelog.html:779` にコメント跡）。今は `ClaudeReportHint` パネルでJSONをエクスポートしてClaudeアプリに手動で貼るよう案内するのみ。

## 1. タブ別機能

### ホーム
- 今日の日付・曜日、気分絵文字（日記タブへのショートカット）、`ExamCountdown`、`StopwatchCard`、`DayPlanCard`、当日タスク一覧（繰り返し+単発統合）、クイック追加入力
- 30秒ごと + `focus`/`visibilitychange` で「今日」を再同期（開きっぱなしで日付を跨いでも古いままにならないように）

### ExamCountdown（`lifelog.html:715`）
- **要更新/事実上死んでいるコード**: `COUNTDOWN_EVENTS` がハードコード（模試 2026-07-18〜21、本試験 2026-08-21〜23）。現在日付(2026-08-24)では両方とも過去なので何も表示しない。編集するか削除するか検討要。

### ストップウォッチ（StopwatchCard / RunningIndicator）
- カテゴリ: work(📚勉強) / life(🍽️生活必要) / other(🛒その他必要)
- work選択時は当日の勉強記録(study-records)への紐付けが必須（新規作成も可）。紐付けなしでは開始不可
- `stopwatch.date !== 今日` の場合は「日付不一致」警告表示（3時境界をまたいで動かしたまま日付が変わったケースを想定）
- リセット時、未保存の経過時間があれば `confirm()`

### ポモドーロ
- 集中/休憩モード切替は `App` コンポーネント直下の `useEffect`（`lifelog.html:524-537`）が `setTimeout` で管理 → Studyタブを開いていなくても自動遷移・音再生・保存が走る
- 音はファイルではなく `AudioContext` でオシレーター生成（`try/catch` で無音フォールバック）
- `completedToday` は `pomodoro.lastDate !== todayStr()` で日次リセット

### 勉強タブ
- 日別の勉強記録: 科目(自由文字列) / activityType(講義・復習・模試) / subCategory(計算・理論) / 予定時間・実績時間
- 「前日コピー」は実績を0にリセットして予定だけ引き継ぐ
- **科目マスタ削除は既存レコードに非カスケード**: `SubjectManager` で科目を削除しても `study-records` の科目文字列はそのまま残る（FKではなく生文字列）。`SubjectStatsCard` は記録側の科目も合算して救済しているが、他の箇所（円グラフの色付け等）は救済していない
- **孤立科目の色衝突**: `subjectColor()` は見つからない科目を index 0（常に緑）にフォールバックするため、複数の削除済み科目が同じグラフに出ると区別がつかなくなる（`lifelog.html:195-198`）
- NotionエクスポートのCSVインポート対応（`parseCSV`/`parseNotionDate`）。ファイルアップロードまたは貼り付け、必須列: 名前/日付/実際時間、任意: 内容1/内容2。プレビュー確認後にコミット

### 日記タブ
- 気分(1-5)・睡眠・体重・時間配分（予定/実績: 勉強・生活必要・その他必要・睡眠・寝つき待ち・余剰）
- **予定値の引き継ぎ**: その日の記録が未作成なら、直近過去日の `planned` を自動で下書きにコピー（「✓ 前回の予定を引き継ぎ」バッジ）
- **勉強タブに記録があると日記側の実績勉強時間は読み取り専用になる**（`hasStudyRecords` で分岐、`lifelog.html:1236-1237, 1290`）。日記自身の `actual.work` フィールドは値としては残るが表示・集計には使われなくなる（この挙動は Dashboard 側の `getWorkActualForDate` でも同様）
- 睡眠計算は「昨日の就寝〜今日の起床」ベース。昇日データがない場合は今日の就寝時刻で仮計算し警告表示
- 時間計算はすべて `HH:MM` 文字列をminute単位に分解する自前実装（Dateオブジェクト不使用）。不正な文字列に対するバリデーションはなし
- 実績合計が24:05を超えると警告（0.05は浮動小数点誤差の許容用フェイク値）
- `NoteEditor` は正規表現ベースの自前箇条書き/インデント処理（textarea手組み）。**自省録の `BulletEditor` と別実装で重複**（後述）

### メモタブ
- タグ付き自由メモ、ピン留め、検索、タグフィルタ。ピン留め優先→更新日時降順でソート

### 自省録（Journal）
- カテゴリ（サイドバー）→エントリ（サブタイトル・日付・階層箇条書き）の2階層構造
- `BulletEditor` は独自の階層箇条書きエディタ（最大4階層、Tab/Shift+Tabでインデント、Backspaceでの outdent/マージ、上下矢印でフォーカス移動）
- カテゴリ・エントリともにHTML5ネイティブD&Dで並び替え可能。**ネイティブD&Dはタッチ非対応**なのでスマホ・タブレットでは並び替えできない可能性が高い（他はTailwindでレスポンシブ対応してるのに、ここだけモバイル非対応の穴）

### タスクタブ
- **繰り返しタスク**: daily / weekly（`interval`で隔週・N週ごと、`anchor`日付基準） / monthly（複数日付指定）。カテゴリ管理（削除時は既存タスクを「その他」に再割当、削除はしない）
- 隔週・N週ごとの起点(`anchor`)は作成時に `interval > 1` を選んで初めて入力欄が出る仕様。後から weekly→隔週に変更した場合、anchor未設定だと `createdDate` にフォールバックし、意図しないズレが起きうる
- **単発タスク**: 優先度・任意メモ・フィルタ（今日/今日以降/すべて）
- **オブジェクト形状の不整合（バグではないが要注意）**: ホームタブ経由で作るタスクには `note` フィールドが無く、タスクタブ経由では常に `note: ''` が付く。表示側は `task.note || ''` でガードしているのでクラッシュはしないが、将来リファクタする際は生成箇所を一本化した方がよい

### リストタブ（Wishlist）
- 複数の名前付きリスト、各アイテムに任意カテゴリ（リストごとの候補のみ、グローバルマスタなし）・達成フラグ・達成日（トグルONで自動スタンプ、OFFでクリア）

### 振返（Dashboard）
- 期間選択: 週間(7d)/月間(30d)/カスタムN日(1-365)
- **要注意バグ疑い（タイムゾーン）**: `cutoffStr` の算出だけ `toISOString()`（UTC）を使っており、他の箇所で徹底されている自前の `formatLocalDate()`（ローカル日付）と不整合（`lifelog.html:2011-2013`）。JSTユーザーが早朝（このアプリが想定する「深夜勉強→3時境界」の時間帯）に開くと集計期間が1日ズレる可能性がある
- グラフ（気分・睡眠・体重・勉強予定vs実績・目標達成率）はRecharts。目標達成率は日記の有無に関わらず期間内の全カレンダー日で集計（明示コメントあり）
- 「PDFとして保存」は `window.print()` を呼ぶだけ（印刷用CSSあり）
- `ClaudeReportHint`: AIレポート機能が過去に削除された痕跡（前述）

### 設定タブ
- 現在のレコード数サマリー表示
- **エクスポート**: `lifelog-backup-{UTC日付}.json`（ダッシュ区切り）としてダウンロード。`stopwatch`/`pomodoro`（実行中タイマー状態）は**含まれない**
- **インポート**: ファイル選択のみ（貼り付け不可）。Merge（idで重複除去/浅いマージ）かReplace（全置換）を選んでから読み込み、プレビュー後に確定ボタン。Replaceは赤字で警告表示
- **「全データ削除」ボタンは存在しない**。データ消去はReplaceモードでの空/最小JSONインポートか、ブラウザのlocalStorage手動クリアのみ
- exportの `version: 3` フィールドは書き出されるだけで、インポート時のマイグレーション分岐には一切使われていない（読み取りは既知キーの有無チェックのみ）

### Googleドライブ連携（GoogleDrivePanel）
- OAuth PKCE + client_secret 併用という変則構成（本来PKCEはpublicクライアント向けだが、client_secretも送っている＝Webアプリケーションタイプのクライアントを使う設計）
- クライアントID・シークレットは `localStorage` に**平文保存**（`googleClientId`/`googleClientSecret`）。エクスポート/インポート対象外（ブラウザプロファイル固有）
- **セキュリティメモ**: シークレットが平文でlocalStorageに残り、通信のNetworkタブでも見える。実害の範囲は `drive.file` スコープ（このアプリが作成したファイルのみ）に限定されるが、共有PCなどでは注意
- リダイレクトURIは「現在のページの正確なURL」を Google Cloud Console に事前登録する必要あり。`file://` では動作しない（`crypto.subtle` とpopupフローの制約）
- バックアップファイル名は `lifelog_backup_{ローカル日付}.json`（アンダースコア）— **手動エクスポートのファイル名規則（ダッシュ+UTC日付）と不一致**
- 復元は `name contains 'lifelog_backup'` で検索するため、手動でDriveにアップロードした別名ファイルは復元候補に出てこない

## 2. データモデル一覧

| キー | 形 | 備考 |
|---|---|---|
| `diary-entries` | `{ [date]: {mood, wakeTime, bedTime, sleepDelay, weight, planned:{work,life,other}, actual:{work,life,other}, note} }` | |
| `tasks` | `[{id, text, priority, done, date, note?}]` | note有無に生成元による不整合あり |
| `wishlists` | `[{id, name, items:[{id,text,category,achieved,achievedDate}]}]` | 初期値1リスト |
| `recurring-tasks` | `[{id, text, priority, category, createdDate, recurrence}]` | recurrence: daily / weekly(days,interval,anchor) / monthly(dates) |
| `recurring-categories` | `string[]` | 初期値: 家事・健康・仕事・その他 |
| `recurring-done` | `{ [date]: string[] }` | 完了済み繰り返しタスクIDのリスト |
| `day-plans` | `{ [date]: {overall, overallDone, blocks:[{id,start,end,text,done}]} }` | |
| `stopwatch` | `{startedAt, accumulated, category, date, studyRecordId}` | グローバル単一（カテゴリ別ではない） |
| `pomodoro` | `{mode, startedAt, pausedRemaining, focusMinutes, breakMinutes, completedToday, lastDate}` | |
| `study-records` | `[{id, date, subject, activityType, subCategory, estimated, actual}]` | subjectは生文字列（FKでない） |
| `study-subjects` | `string[]` | マスタ、削除は記録に非カスケード |
| `memos` | `[{id, text, tags, pinned, createdAt, updatedAt}]` | |
| `journals` | `[{id, title, createdAt, entries:[{id, subtitle, date, bullets:[{id,text,level}]}]}]` | |
| `googleClientId`/`googleClientSecret` | 文字列 | 本体データとは別キー、export対象外 |

### 主要な連動ロジック
- `getWorkActualForDate()`: その日に `study-records` があれば合計実績時間を優先、なければ日記の `actual.work` を使う。→ Study使い始めると日記の勉強実績欄は事実上無視される
- `stopwatch.studyRecordId` が指す記録が削除された状態で保存すると、`subject: '⚠️ 復元(元項目消失)'` という復旧用レコードを自動生成する救済ロジックあり（`lifelog.html:544`、意図的な設計）
- life/other カテゴリのストップウォッチは `diaryEntriesRef`（ref経由、stateの古い参照によるバグ回避）で `diary-entries.actual[category]` に直接加算

## 3. 既知の注意点・脆さ

- **3時境界(`DAY_BOUNDARY_HOUR=3`)が全箇所で一貫していない**: `todayStr()` は考慮するが、`nowHM()`/`isBlockNow()`（DayPlanCardの「●今」表示）は生の時刻を使うため、0-3時台のブロックで「今」判定がアプリの日付概念とズレることがある
- **Dashboardのタイムゾーンバグ**: `cutoffStr` だけ `toISOString()`(UTC)を使用。他は `formatLocalDate()` に統一されているのに、ここだけ不整合。JST早朝利用で集計期間が1日ズレる可能性（要修正候補）
- **エクスポート/Driveバックアップのファイル名規則が別々**（ダッシュ+UTC vs アンダースコア+ローカル日付）
- **サイレントな空catchブロック多数**: 初回ロード時（`stopwatch`/`pomodoro`/`study-records`/`study-subjects`/`memos`/`journals`）の読み込み失敗はユーザーに一切通知されず、静かにデフォルト値へフォールバックする。`localStorage` 破損時などに気づきにくい
- **BACKUP_DATAのシード対象が不完全**: フォールバック初期値があるのは `diary-entries`/`tasks`/`wishlists`/`recurring-tasks`/`recurring-categories`/`recurring-done`/`day-plans` のみ。`stopwatch`/`pomodoro`/`study-records`/`study-subjects`/`memos`/`journals` にはシードがなく、読み込み失敗時は単に空になる
- **全データ削除ボタンなし**（Replaceインポートか手動localStorageクリアのみ）
- **マージインポートはlocal優先（idが既存なら取り込み側を破棄）**: 「最終更新が勝つ」方式ではないので、真のマルチデバイス同期用途には不向き
- **ExamCountdownのハードコード日付が過去化**（要更新/削除検討）

## 4. 重複・未整理コードの候補（将来リファクタ時に検討）

- `NoteEditor`（日記、テキストエリア＋正規表現の箇条書き処理）と `BulletEditor`（自省録、構造化配列＋level管理）が概念的に同じUXを別実装で持っている
- `JournalView` 内、カテゴリ並び替えD&Dとエントリ並び替えD&Dがほぼ同一ロジックの重複（`lifelog.html:1644-1674`）
- タスク生成箇所（ホーム経由 / タスクタブ経由）でオブジェクト形状が微妙に違う（`note`の有無）→ 共通ファクトリ関数化が望ましい

## 5. 今後の作業候補（メモ）

- [ ] Dashboardの `cutoffStr` をUTCからローカル日付(`formatLocalDate`)に統一
- [ ] バックアップファイル名規則を統一（ダッシュ/アンダースコア、UTC/ローカル日付）
- [ ] `ExamCountdown` の日付を最新化 or この機能自体の要否を検討
- [ ] 主要ロード処理（stopwatch/pomodoro/study-records等）にエラー時のユーザー通知を追加するか検討
- [ ] 「全データ削除」ボタンの追加要否
- [ ] タスク生成ロジックの共通化（note欠落の解消）
- [ ] 自省録/日記の箇条書きエディタ統合の要否

---
*このメモは 2026-08-24 時点でのコード読解に基づく。編集後は該当箇所を更新すること。*
