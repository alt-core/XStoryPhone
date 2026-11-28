# シナリオ作成

制作上の正本はGoogle Sheetsです。メモ・画像・通知・状態・hookを含む制作表を明示的にpullし、取得したローカルTSV一式から検証・生成します。デモは取得済みTSVを同梱しているため、Sheetへ接続せずビルドできます。接続設定、pull/compare/put、安全な投入手順は[Google Sheetsでの制作・同期](spreadsheet-authoring.md)を参照してください。

- `scenario/<作品>/scenario.source.json`: Sheet名と論理表IDの対応、TSV取得先などの設定。本文を直接記述するファイルではありません。
- 設定の`exportDir`にある`<Sheet名>.tsv`: 全制作表のローカル取得データ。デモでは`scenario/demo/authoring/`です。
- `public/`以下: 画像・音声・動画・作品HTMLなどの実ファイル。TSVから参照します。

`npm run scenario:build` は取得済みTSVを検証し、クライアント用とWorker用のデータ、型付きhook handlerを生成します。Google Sheetsを自動取得・更新する処理ではありません。内部IDから公開IDも同時に生成するため、生成済みファイルを手で編集しないでください。別の`scenario.json`や`hooks.ts`を作者原本として併用しません。

デモを残して別の作品を作る場合は、`scenario/demo` を作品用ディレクトリへ複製します。リポジトリの既定は `package.json` に次の設定を追加して選べます。dev・build・検証・Sheets同期・制作ツールで共通です。

```json
"xstoryphone": { "scenarioDir": "scenario/my-story" }
```

選択順は `XSTORYPHONE_SCENARIO_DIR` → `package.json` の `xstoryphone.scenarioDir` → `scenario/demo` です。パスはリポジトリ直下を基準に解決します。一時的に別の作品を選ぶ場合は環境変数で上書きします。`npm test` は作品設定によらずエンジンのdemo fixtureを使い、実行前の生成物を復元します。

```sh
XSTORYPHONE_SCENARIO_DIR=scenario/my-story npm run scenario:build
XSTORYPHONE_SCENARIO_DIR=scenario/my-story npm run dev
```

## 制作表の一覧

表名は論理IDです。実際のSheet名とTSV名はmanifestの`tables`で対応させます。デモは次の26表を持ちます。

| 表 | 内容 |
|---|---|
| `project_constants` | 作品・端末・検索AIの定数、公開範囲、保存方式 |
| `state_vars` | 型付き状態変数、初期値、enum、Stageへの公開指定 |
| `home_items` | ホームのアプリ、修復状態、検索語、バッジ条件 |
| `message_items` / `chat_items` | 会話相手・ルーム、初期履歴、入力設定、talk全体の修復 |
| `call_items` | 着信履歴・留守番電話、音声、書き起こし |
| `gen_audio` / `incoming_calls` | 生成音声定義／着信・字幕 |
| `todo_items` / `notifications` | ToDo／通知 |
| `hooks` / `passwords` | eventと同期script／添付・作品アプリの入力口の正答 |
| `calendar_items` / `photo_items` / `note_items` | 予定／画像・動画／メモ |
| `radio_items` | ラジオの音声、cue、字幕、投稿フォーム |
| `talk_people` / `talk_flow` / `talk_blocks` | 発話者／分岐／台本・添付・Quick Reply |
| `assistant_messages` / `attachments` | 補助案内文／素材・添付と検索導線 |
| `mail_items` / `browser_items` | メール／ブラウザのタブ |
| `talk_history` / `schedules` / `project_items` | 初期履歴の部分修復／初期予約／作品固有アプリの項目 |

追加5表の`mail_items`、`browser_items`、`talk_history`、`schedules`、`project_items`は、未使用ならmanifestから省略できます。それ以外は表を用意し、使わない表はheaderだけ残します。検索AIは通常のtalkへ統合されており、専用の検索返答表はありません。

各表のA列は`comment`です。`#part名`だけを置いた行は、それ以降の所属partを指定します。通常のデータ行はcommentを空にし、`notes`は制作メモに使います。`talk_blocks`はさらに`*talk_id`、block名、`---`等をcomment列の構造として使います。空欄継承は`talk_flow`のtalk/from、`hooks`のevent、`attachments`のtype、`calendar_items`のdateだけで、part境界では解除されます。継承値を消すときは`-`を指定しますが、解除結果が必須セルの空欄ならエラーになります。行を無効にする指定ではありません。必要なheader、未知列、参照先、型はビルド時に検証します。partを使わない作品は宣言不要です。[partの制作ルール](static.md#partの所属)も参照してください。

以下の表やコード例はSheetsのセル内容を表します。TSVを直接編集する場合、改行・タブ・引用符を含むセルはTSV規則でquote/escapeしてください。

## 端末設定

`project_constants`のkey/valueで設定します。`exposure`は`public`または`private`です。任意の作品定数も同じ表へ追加できますが、秘密情報をpublicにしないでください。

| key | value例 | 用途 |
|---|---|---|
| `project.id` / `project.name` | `my_story` / `My Story` | 安定した作品ID／作品名 |
| `device.os_name` / `search_agent.name` | `StoryOS` / `ナビ` | 画面上の名称 |
| `device.date` / `device.time_label` | `2026-08-12` / `20:14` | 作中の日時 |
| `talk.clock` | `scenario` | 発話の表示時計。`real`（既定）/ `scenario`。exposureはprivateで記述し、解決済みのモードだけをクライアントへ自動公開 |
| `messages.input_visible` / `chat.input_visible` | `false` | メッセージ／チャットの自由入力欄の初期表示。省略時`true`、各会話行の指定を優先。exposureはprivateで記述 |
| `player.access_code` | `required` | browserの任意入場制限。`none`（既定）/ `required`。APIの`ACCESS_CODE_SECRET`も必要 |
| `device.wallpaper_url` | `/media/wallpaper.svg` | 壁紙 |
| `device.focused_max_scale` | `1.2` | 枠付きのfocused端末の拡大率上限。1以上の有限数、exposureはpublic。未指定時は1倍 |
| `device.lock_method` | `none` | `player-passcode` / `fixed-pin` / `none` |
| `device.lock_pin` | `0420` | fixed-pin時だけ指定し、exposureはprivate |
| `device.unlock_load_part` | `evidence` | PIN正解後に取得するpart。空欄は追加なし、複数はセル内改行 |
| `player.mode` | `server` | `server` / `browser` / `static`。省略時server |
| `features.llm` | `false` | LLM有効化。privateの設定値 |
| `search_agent.start` | `intro` | 検索AIの初期block/step。改行区切り |

日時は実世界の特定の瞬間ではなく、タイムゾーンを持たない作中の暦日・表示時刻です。日付は`YYYY-MM-DD`で、UTCへ変換せずロック画面とカレンダーの表示週へ使います。`calendar_items.date`も同じ形式です。

進行中は予約状態変数`os_date`と`os_time_label`を更新できます。上の定数が初期値になるため、`state_vars`へ重ねて宣言しません。hookのscriptセルには`state.set("os_date", "2026-08-13")`、会話のsetセルには`os_time_label = "21:30"`のように書きます。日付が変わるとカレンダーはその週を表示します。

`talk.clock=scenario` の場合、メッセージ・チャットの新しい発言は、追加時点の `os_date` / `os_time_label` を使って日付・時刻を表示します。プレイヤーの投稿はruleのset適用前、応答は適用後、hookの `talk.addBlock` はその記述位置までの状態を捕捉します。送信中の仮表示も、送信開始時点の公開済み作中日時を使います。後から時計を進めたり戻したりしても、過去の発言日時や履歴順序・既読は変わりません。初期履歴は引き続き `talk_blocks.time` の指定を使います。

作中時計を変更しない間は、投稿・応答とも同じ作中日時を表示します。発話数や実際の経過時間で日付・時刻を自動的に進めません。年越しなどの演出はsetやhookで時計を明示的に変更してください。`HH:mm:ss` の数値時刻も、表示は従来どおり分までです。「夕方」などの任意の時刻ラベルは、その表記を保持します。端末のタイムゾーンによる時差は付けません。

server/browser/staticで同じ規則を使います。時刻欄のない検索AIには表示日時を追加しません。設定変更前の発言へ日時を後付けすることはありません。内部の `sentAt` は記録順序のための実時刻を保ち、公開messageの `displayTime` が作中の表示文字列です。設定はビルド時に型付きの実行設定へ変換されます。staticにもその設定を渡しますが、作品独自のprivate定数をまとめて公開するものではありません。

固定PINは4〜8桁の数字文字列です。Sheetで先頭ゼロを落とさず文字列として保持してください。正答はクライアントへ出さず、server/browserではAPIで、staticでは部分hashと回答JSONで判定します。入力画面の順序と保存方式は[プレイヤー進行の保存モード](player-modes.md#プレイヤーパスコードとロック画面)を参照してください。

破損リンクを含む検索ナビの操作案内は`assistant_messages`で制作します。必須定数と初期画面の値はデモ表を基に編集し、`client.*`と`device.lock_pin_length`は自動生成されるため書きません。

## 初期UIの画像と告知

次の任意設定も`project_constants`の行として追加できます。すべてexposureは`public`です。未指定なら標準表示を維持します。

| key | 用途 |
|---|---|
| `search_agent.sprite_url` | 検索ナビのスプライト画像URL |
| `effect.game_over_image_url` | GAME OVER演出のロゴ画像URL |
| `effect.all_clear_image_url` | ALL CLEAR演出のロゴ画像URL |
| `start_confirmation.notices` | 開始前の追加告知。セル内改行で1項目ずつ |

スプライトは8列×9行で、標準は1536×1872px（1セル192×208px）です。待機は1行目の左から6枚、喜びは4行目の左から4枚を使います。画像取得に失敗したら一度だけ標準画像へ戻します。作品画像は標準の自動生成先とは別pathへ置いてください。

告知は標準の保存・通信説明へ追記され、本文領域内でスクロールします。対応する`**強調**`だけを太字にし、HTML・リンクは解釈しません。

これらの設定値と画像URLは開始前から配布されます。未到達の結末・謎の答えを隠すための設定ではありません。秘密の画像や本文は到達条件・partを使って後から公開してください。

## アプリとコンテンツの状態

`home_items`と各コンテンツ表の`initial`は次の3種類です。空欄はnormalです。`repair_label`は破損時の名称です。

| 値 | 初期表示 | 検索結果から開いた時 |
|---|---|---|
| `normal` | 通常表示 | そのまま開く |
| `repairable` | ノイズ混じり、通常利用不可 | 修復して開く |
| `hidden` | 通常経路には表示しない | 表示して開く |

検索は対象を修復しません。`POST /api/content/opened` が成功した時だけ修復し、`content_repaired`、`content_opened` の順でhookを実行します。

標準で使えるアプリIDは次の9つです。

- `phone`
- `messages`
- `mail`
- `notes`
- `photos`
- `calendar`
- `radio`
- `chat`
- `browser`

`message_items`と`chat_items`にtalkのid/name/startを書き、`talk_people`と`talk_blocks`、`talk_flow`、`attachments`で内容を組み立てます。`start`は初期blockの改行区切りです。talk全体を修復する場合はその行のinitial/search/repair_labelを使います。入力欄の表示と入力許可はinput_visible/input_enabledで独立に指定できます。input_visibleの空欄はproject_constantsのアプリ別既定値（未設定時true）を使い、input_enabledの空欄はtrueです。詳しくは[会話エンジン](conversation.md#talk全体の修復)と[入力欄とQuick Reply](conversation.md#入力欄とquick-reply)を参照してください。

過去履歴の一部分だけを壊す場合は`talk_history`にid、talk、block、initial=repairable、repair_label、searchを書きます。対象blockはそのtalkのstartに一度だけ含まれる必要があり、各発話のtimeも必須です。talk全体の修復との併用、repeatや途中追加blockの部分修復はできません。連続する破損範囲はまとめて表示し、検索結果から開くと復元blockの先頭へ移動します。

### 一覧と詳細

メモ・メール・アルバム・電話・メッセージ・チャット・ブラウザは、一覧と詳細の2画面で構成します。詳細の左上には一覧へ移るボタンがあります。アルバムでは画像の表示領域を広く取り、このボタンを画像に重ねます。

| アプリ | ホームから開いた時 | 外から項目を開いた時 |
|---|---|---|
| メモ・メール・アルバム・電話 | 一覧 | 詳細 |
| メッセージ・チャット・ブラウザ | 前回の項目。なければ先頭の項目 | 詳細 |

外から開く操作は、通知、検索結果、会話内リンク、会話内のメディア、共有カード、オールクリアの行先です。カレンダー・ラジオ・作品固有アプリは1画面のままです。

- **`content_opened`の発火**: 詳細に入るたびに発火します。一覧を挟んで同じ項目を開き直した時や、端末の戻る・進む操作で詳細へ戻った時も発火します。一覧の表示では発火せず、アプリを開いただけで先頭の項目を開封しません。
- **破損した項目**: 選んでも詳細へは移らず、ノイズと`blocked_link`の案内を表示します。一覧ではノイズの表現で見分けられます。
- **表示中の項目が消えた時**: condで一覧から消えた場合は一覧へ戻り、何も発火しません。
- **端末の戻る操作**: 操作した順に画面をさかのぼります。一覧と詳細の行き来も1回の操作です。
- **開けなくなった項目へ戻った時**: 戻った先の項目を開けなくなっていれば、そのアプリの一覧を表示します。

検索AIを開く操作も履歴に残ります。同じ画面で検索AIを閉じると一つ前の閉じた状態へ戻り、ブラウザの「進む」で再び開けます。閉じた後に別の画面へ進むと、再表示用の「進む」履歴は破棄されます。

### メモ・メール

`note_items`にid/title/bodyを書きます。`mail_items`はメール1通で1行とし、from/to/subject/date/body、必要ならccを書きます。アドレスは不要で、宛先が複数の場合も名前を1セルへまとめます。メール日付は変換や自動ソートをせず表示し、一覧順は表の行順です。

メールの一覧には差出人・日付・件名を、メモの一覧には題名を表示します。本文は詳細を開くまで表示しません。

`note_items.tags`と`photo_items.tags`は任意の改行区切りです。タグは記述順で並び、多い場合は横スクロールします。メモでは詳細の題名の直下、アルバムでは画像の下端（動画では再生操作の上）に重ねます。一覧には表示せず、絞込みにも使いません。

| 表 | id | titleまたはsubject | その他のセル例 |
|---|---|---|---|
| note_items | old_note | 古いメモ | body=`写真の色を確認してください。`、initial=`repairable`、search=`古いメモ` |
| mail_items | notice_mail | お知らせ | from=`案内係`、to=`プレイヤー`、date=`2026年8月12日 19:40`、body=`メール本文` |

### 画像・動画・添付

素材URLは`attachments`のid/type/assetで登録します。typeはimage/audio/video/documentです。`photo_items.image`、audio、videoはURLではなく、そのattachment IDを参照します。

| photo_itemsの指定 | 表示 |
|---|---|
| image | 静止画像 |
| image＋audio | 静止サムネイルと音声を組み合わせた動画（内部形式still_video） |
| video、必要ならimage | 実動画。imageは任意のポスター画像 |

例えばattachmentsに`id=station_image / type=image / asset=/media/station.webp`を置き、photo_itemsに`id=station_photo / image=station_image`を書きます。写真・動画にタイトルの属性はありません。descriptionは会話判定・監修用の内容説明であり、アルバムへ表示する本文ではありません。検索結果では素材に応じて「写真」または「動画」と表示します。

会話で添付する場合はtalk_blocksのattachmentに同じIDを書きます。attachmentsのcontentは対応するコンテンツID、posterは画像attachment IDです。画像・音声・動画とアルバム項目の対応は生成時に作られ、会話内メディアからアルバムへ移動できます。still_videoと実動画の両方をメッセージ・チャットへ添付できます。

添付がアルバム項目の主メディアとして一意に対応するときは、アルバムの行先を重ねて記入する必要はありません。主メディアはvideo、audio、imageの順に決まり、そのIDを主メディアとして参照するphoto_itemsが1件なら、ビルド時に内部のalbumContentIdを生成します。会話上で表示されたメディアは、表示観測処理を通じてhidden/repairableのアルバム項目へ登録されます。条件やpartの取得状態、親アプリの利用条件は変更しません。

attachments.contentは関連コンテンツIDです。アルバム項目を指定した場合はその行先を優先しますが、メモ等の別のコンテンツを指定した場合は、それをアルバムの行先だと解釈しません。関連コンテンツとアルバムの行先は内部で分け、作者のcontentを書き換えたり、同じ情報を別のTSV列へ要求したりしません。

| attachments.contentの指定 | 操作上の意味 |
|---|---|
| lock=passwordあり | passwordの判定・開錠対象 |
| 非鍵付きでphotos項目 | 関連先と、明示したアルバム移動先 |
| 非鍵付きでnotes等 | 関連コンテンツ。これだけで画像タップをメモへ飛ばす指定にはならない。search/search_appがあれば添付検索の対象にも使う |
| 空欄 | 主素材から一意に決まるアルバム先だけを補完する |

同じ主メディアを複数項目が参照し行先が決まらない場合は、警告し、添付からの自動登録・移動を行いません。素材の再利用自体をビルドエラーにはしません。また、静止画＋音声の静止画側や動画のポスターからは対応を補完しません。鍵付き添付のcontentは、開錠対象として引き続き明示します。

attachments.contentでアルバム項目を明示した場合は、会話内の画像・音声・動画のタップもその項目へ向かいます。未表示・未修復などで開けない場合、同じ素材を使う別項目へは差し替えません。

疑似動画は画像＋音声で一つのコンテンツです。会話へ添付する場合はtalk_blocks.attachmentにaudioの添付IDを指定し、そのattachments.posterに画像の添付IDを指定します。アルバムから送信する場合も画像＋音声をまとめて扱います。表紙画像だけから動画を登録したり、動画へ移動したりはしません。画像添付のcontentに疑似動画・実動画を指定する記述は制作エラーにします。

行先はビルド時に確定し、現在利用可能な先頭項目へは差し替えません。表紙画像やURLの一致も行先の根拠には使いません。

photo_itemsでvideoとaudioを併記しても、audioで動画の音声を差し替える機能はありません。無視されるaudioは制作時に警告し、存在しない素材IDや異なるtypeの指定はエラーにします。

鍵付き添付はattachmentsにlock=passwordとcontentを指定し、`passwords`にcontent、引用符付きpassword候補、load_partを書きます。候補と複数partはセル内改行で列挙します。load_part空欄は追加取得なしです。document型はbodyが必要です。server/browserの判定はAPI側で行い、staticは[回答JSON方式](static.md)を使います。通常の一覧項目を持たない鍵付き添付も定義できます。

attachments.search_appは検索結果を開くアプリだけの設定です。添付型passwordの開錠資格は、実際に会話でその添付を表示済みかと表示条件で確認し、検索先では制限しません。作品アプリ型passwordは当該contentの利用条件で確認します。

attachments.condは添付検索の候補条件です。会話に書いた添付メディア自体の表示を止める条件ではありません。到達前の本文・素材はtalkやコンテンツの条件、partで制限してください。

鍵付きの画像・音声・動画・文書は、メッセージとチャットの両方で扱えます。解錠後のメディアは通常添付と同じ部品で表示・再生し、アルバムの対応先があれば移動できます。対応先はcontentによるアルバム項目の明示、または主素材を参照するphoto_itemsが一意であることから決めます。対応がない場合は会話内で表示・再生します。表紙だけを動画本体へ結び付けません。

添付型passwordでは一つのcontentに一つの添付定義を対応させます。同じ添付を複数発話で再利用することや、別contentに同じ正答を設定することはできます。異なる添付を同じ開錠contentへ重複定義することは、表示の取り違えを防ぐため制作エラーにします。

対応先のアルバム項目は解錠成功時に登録されます。受信・表示観測だけでは登録せず、条件や未取得part、親アプリの利用条件も迂回しません。対応先が未取得partなら暗黙には読み込みません。同時に登録するにはpasswords.load_partへ必要なpartを指定してください。アルバム項目のcondや親アプリの条件を満たしていなければ、満たすまでアルバムには表示されず、画像タップによる移動もできません。

自動登録だけではcontent_repaired hookを追加発火しません。開錠の演出はcontent_unlocked、項目を開く操作の演出はcontent_openedで記述します。

`passwords.content`には、登録済み作品アプリの`project_items.id`も指定できます。この場合は添付行なしで、[Stageの入力装置から解錠](extensions.md#stageの入力装置からpasswordを判定する)できます。対象は条件を満たし、取得済み・利用可能であることが必要です。正答や未取得本文を公開recordへ記述しないでください。

### 電話の字幕と書き起こし

`incoming_calls`にid/name/audioを、`call_items`に履歴のid/name/kind/at/duration/audioを書きます。audioはaudio型attachmentのIDです。履歴のcall_itemsでは`gen_audio:ID`も指定できますが、どちらも一つだけです。実着信のincoming_callsは固定音声のみで、着信と履歴は独立した定義です。

両表の任意のtranscriptセルへ、次のJSON配列を記述します。これは1セル内の字幕データであり、別のシナリオJSON原本ではありません。

```json
[
  { "atMs": 0, "text": "もしもし。" },
  { "atMs": 1200, "text": "確認したいことがあります。" }
]
```

着信時は音声位置に同期した字幕を表示し、履歴では全文をスクロールして読めます。字幕は任意で、省略した場合は音声だけです。同じ通話の字幕と履歴を一致させたい場合は同じ配列を使います。

`call_items.kind`はincoming/missed/outgoing/voicemailです。voicemailは一覧で「留守番電話」と表示し、audio/transcriptの再生・書き起こし機能は他の履歴と共通です。atは表示時刻、durationは「18秒」などの表示用文字列です。

`atMs` は音声開始からのミリ秒で、昇順に書きます。着信中の字幕同期には使いますが、履歴詳細の書き起こしにはタイムスタンプを表示せず、本文だけを順番に並べます。着信履歴へ案内する場合は、会話blockに `[着信履歴](open:phone:content_id)` のリンクを置けます。

### ブラウザ

`browser_items`の1行を1つのタブとして表示します。id/title/urlを書き、タブ内で移動を許可する追加ページはallowed_urlsへ改行区切りで書きます。例はurl=`/pages/guide-a8k3.html`、allowed_urls=`/pages/details-p2m7.html`です。

URL入力や任意サイトへの移動はなく、指定した同一オリジンのHTMLだけを開けます。HTML内のリンクを押すと、同じタブのページ履歴に積まれます。

- **画面上部の戻るボタン**: タブ内の前のページへ戻ります。前のページがある時だけ表示します。
- **タブ一覧**: タブを選ぶための画面で、閉じる・新規の操作はありません。
- **タブのページ履歴**: タブ一覧で別のタブを経由しても保たれます。
- **端末の戻る操作**: 操作した順に戻ります。直前の操作がタブ内のページ移動なら前のページへ戻ります。
- **外からタブを開いた時**: そのタブの最初のページへ移ります。前に見ていたページへは、画面上部の戻るボタンで戻れます。

表示するHTMLは `public` 以下へ置きます。未修復タブのURLはPlayerStateへ返りませんが、URLを知っていれば静的ファイルへ直接アクセスできます。未到達ページには作品ごとに推測されにくいファイル名を付けてください。iframe内ではフォーム送信、外部ページ、新しいウィンドウを使用できません。ページ内のスクリプトはアプリ本体と同じ権限で動き、セーブデータにも触れられるため、広告や解析タグなどの外部のスクリプトは置かないでください。

## 状態条件による表示

アプリ、コンテンツ、talk、ToDo、通知、補助案内文などの表に`cond`を書けます。条件を満たさない項目はクライアントへ表示されず、検索やAPIの直接呼出しでも利用できません。

`home_items.badge_cond`に条件式を書くと、条件を満たす間だけホームのアイコンへ未読ドットを表示します。メッセージ・チャットの通常の未読判定とはORで扱われます。例えば`cond=clue_reported`、`badge_cond=new_chat_notice`のように別々の条件を指定できます。

状態は`state_vars`にid/type/initialを書きます。typeはboolean/integer/string/enumです。enumはvaluesセルに選択肢を改行区切りで書き、条件式とsetの誤記を検査できます。

| id | type | initial | values |
|---|---|---|---|
| clue_reported | boolean | false | 空 |
| new_chat_notice | boolean | false | 空 |
| visit_count | integer | 0 | 空 |
| chapter | enum | opening | openingとendingをセル内改行で列挙 |
| player_name | string | 空文字 | 空 |

条件式では `!`、`&&`、`||`、`==`、`!=`、整数の大小比較、文字列またはenumに対する `=~` / `!~` の正規表現照合、括弧を使用できます。値だけを条件に書けるのはboolean変数です。`player_input` は会話ruleの `cond` で現在の送信内容を参照する予約変数で、`state_vars`には宣言できません。ほかの表示条件では空文字として扱われます。

```text
clue_reported && visit_count >= 2
chapter == "ending"
player_input =~ /^(はい|了解)/u
```

表示条件は状態変数を更新した次の評価から反映されます。TSVの `set` は `chapter = "ending"` のように書きます。integer変数だけは整数literalによる`count += 1`と`count -= 1`も使えます。右辺の式・状態参照・`++`は使えません。`extract` で抽出した文字列は、string変数に限り `player_name = $extract.name` で代入できます。

作品固有Stageへ公開する必要がある状態だけは、`state_vars`のpublic列をtrueにします。公開値はPlayerStateの`projectState`へ入り、空欄またはfalseの状態変数は返りません。正解、未到達本文、素材URLなどは公開対象にしないでください。ID重複や型不正はシナリオ検証で拒否されます。hookの対象として共有するアプリ・コンテンツ・talkのIDも相互に重複できません。人物や添付等の別名前空間、talkごとのblockスコープは別に扱います。

制作中の既存プレイデータを開いた場合も、あとから追加した状態変数は宣言した既定値として評価され、talkは利用可能になった時点で作られます。一度消したToDoや通知は、シナリオ定義を再生成しても勝手に復活しません。

## 検索語

アプリ、コンテンツ、talkのsearchセルへ、語句を改行区切りで列挙します。行同士はOR、同じ行の空白区切り語句はANDです。例えば次のセルは「古いメモ」を含む入力、または「駅前」と「写真」の両方を含む入力に一致します。

```text
古いメモ
駅前 写真
```

入力はNFKCで正規化し、プレイヤーの入力に検索語が含まれる場合に一致します。短い入力を長い検索語へ逆向きに一致させることはありません。

コンテンツ自身の`cond`を満たしていれば、親アプリが未修復でも検索結果には現れます。既定では、その結果を開こうとした時は修復せず、まだ開けない旨を検索AIが返します。

`project_constants` に `content.repair_parent_app = true`（exposureはprivate）を指定すると、検索済みのコンテンツや会話ルームを開く際に、未修復の親アプリも同じ操作で修復します。親が `repairable` でcondを満たし、必要なpartを取得済みの場合だけです。hiddenアプリ、未取得part、条件不成立、未検索のIDを指定する操作では解放しません。添付から別アプリを横断的に修復する設定ではありません。

子自身が `normal`、または修復済みでも、親アプリが未修復ならこの操作の対象です。親が修復された後の通常コンテンツは、新たな検索では修復対象になりません。

hookの順序は、親アプリの `content_repaired` → 子自身の `content_repaired`（必要な場合）→ 子の `content_opened` です。親の `content_opened` は追加しません。変更は一括保存し、hook拒否時は親だけ修復した状態を残しません。途中で終了演出が指定されたら後続hookを止めます。設定省略・falseの場合は従来どおりです。

`repair_label` は修復前に表示する壊れた名称です。

検索AIの案内文、ヒント、検索結果の前後に出す台詞は、固定の`search_agent` talkとして`talk_blocks.tsv`と`talk_flow.tsv`へ記述します。固定の発見／未発見メッセージはなく、作品に合う文面をblockとして定義できます。検索実行と入力欄制御を含む書き方は[会話エンジン](conversation.md#検索ai-talk)を参照してください。

## ラジオの再生条件と音声cue

`radio_items.playback_cond`が偽の間は音声情報をクライアントへ渡さず、playback_disabled_labelを表示します。投稿フォームはform_disabled_condが真の間だけ無効になります。どちらの条件式もサーバーで評価され、条件式自体はクライアントへ公開されません。

HTMLフォームはform_kind=htmlとし、form_id/form_label/form_urlを記述します。フォームhookでは照合済みの`event.formId`と`event.contentId`を直接参照し、入力値とappIdは`event.fields`に入ります。

transcriptセルに着信字幕と同じJSON配列を指定すると、ラジオ再生位置に同期した字幕を表示します。ラジオには全文書き起こし画面はありません。transcriptは任意で、省略した番組は字幕欄を表示しません。

`cues`セルは、cue IDをkey、秒数または`MM:SS`/`HH:MM:SS`をvalueにしたJSON objectです。例えば`{"notice":"00:25","finish":40}`と書きます。build時に時刻順へ並べ、ミリ秒へ正規化します。クライアントには順番と時刻だけを渡し、到達通知を受けたサーバーがcueIdとcueTarget（`content_id:cue_name`）を復元してhookへ渡します。hookはeventをaudio_cue_reached、targetを`content_id:cue_name`とし、`event.cueId / cueTarget / cueIndex`を確認します。

固定音声はaudioセルへaudio attachmentのID、生成音声は`gen_audio:音声ID`を書きます。ラジオだけは、複数音声を改行区切りで順番に列挙できます。生成音声の定義はgen_audio表のid/title/providerで行い、状態と再生URLはラジオ項目と着信履歴のどちらでもサーバー応答時に解決されます。

radio_items・call_itemsの再生指定はaudio列に統一されています。生成失敗時の代替音声はgen_audio表のfallbackへaudio attachment IDを書いてください。再生列の固定音声を暗黙の代替にしません。音声なしの投稿フォーム専用項目は引き続き定義できます。

## チャット再認証

project_constantsの`chat_auth.cond`を満たす間、チャットは再認証画面を表示し、直接投稿も拒否します。`chat_auth.link_sent_cond`は認証リンク発行済みの表示に使います。両定数はprivateにします。リンク発行はcustom event、認証完了はmessage_link_opened hookで書きます。デモのhooks表のsend_chat_auth_linkとverify_chat_authが一巡例です。

## 通知・予定・作品固有アプリ

`notifications`はid/app/target/title/bodyと任意のcondで定義します。targetは同じアプリに属するコンテンツIDまたはtalk ID、アプリのトップへ飛ばす場合はアプリIDです。通知を開くと、その対象へ移動します。`todo_items`はid/text/condで内容を定義し、表示対象への追加・削除はhookで行います。

`calendar_items`にはtitle/date/time/place/memoを書きます。dateは作中の日付で、空欄は直前行から継承します。表示する時刻や場所は文字列です。

初期予約は`schedules`のid/event/delay_msで指定します。fieldsは必要な場合だけ、文字列値のJSON objectを1セルへ書きます（例: `{"source":"opening"}`）。eventには対応するscheduled_event hookのtargetを指定します。進行中の予約には後述の`context.schedule.after`を使います。

作品固有アプリはコード側のregistryと画面componentを登録し、home_itemsへアプリを加え、`project_items`へid/app/recordを書きます。recordはそのアプリ固有のJSON objectを1セルに記述する場所です（例: `{"title":"資料","body":"本文"}`）。標準アプリの本文を別JSON原本へ戻すための欄ではありません。registryの検証と公開投影を通し、未修復のrecordをクライアントへ先に出しません。詳細は[作品固有の拡張](extensions.md)を参照してください。

作品固有アプリのアイコンはregistryで定義するため、home_items.iconは空欄で構いません。標準アプリのiconは従来どおりTSVで指定します。

## 検索AIの吹き出し

`assistant_messages`へid/trigger/bodyと任意のcond/weight/agent_action/hideを書きます。triggerは案内を表示する契機です。

| trigger | 契機と選択順 |
|---|---|
| screen:home / screen:アプリID | ホーム／アプリを表示中の案内 |
| app_unavailable:アプリID | アプリ自体が利用不可。個別行→app_unavailable→blocked_link |
| blocked_link:アプリID | アプリ内の項目が利用不可。個別行→blocked_link |
| search_open_failed | 検索ナビ内で対象を開けなかった時の一時発話。他triggerへはfallbackしない |
| album_added | 受信メディアをアルバムへ登録した案内 |
| repaired:アプリID / repaired | アプリ・コンテンツ・talk全体の修復完了。個別行→共通行 |
| history_repaired:アプリID / history_repaired | 初期履歴の一部の修復完了。個別行→共通行 |

アプリIDは操作対象の所属先です。通知自体は現在画面へ表示します。条件成立済みの候補から、最初に候補がある段階だけをweightで抽選します。操作への返答と通常のscreen案内は混ぜません。

weightは0以上の有限数で、空欄は1です。0の行は抽選対象外となり、その段階に正のweightの候補がなければ共通行へ進みます。必須の共通案内には、base・cond空欄・正のweightの行を少なくとも一つ用意してください。weightは文面の取得条件ではなく、非公開にする条件にはcondやpartを使います。

blocked_link、search_open_failed、album_added、repaired、history_repairedには、それぞれbase・cond空欄の共通行が必要です。デモ表を基に口調やhideを編集できます。典型的なアプリ利用不可の案内はtrigger=app_unavailable:messages、cond空欄の一行で書け、表示のためだけのhookや修復フラグは不要です。

repairedとhistory_repairedの案内は、開いた先の画面に条件成立済みで正のweightを持つ`screen:アプリID`の候補があれば表示せず、その画面の案内を優先します。

操作案内は操作時点の取得済み候補から選び、hookの返答を待ちません。これから送るhookが立てるフラグは、その操作の即時案内の条件には使えません。開封・修復の成否を通信で確認する操作は、結果が確定してから通知します。未取得partや条件不成立の候補は先行配布しません。

吹き出しをタップすると検索AIの会話を開き、閉じるとその表示機会を隠して端へ引っ込めます。別画面から戻れば通常案内を再表示でき、操作案内は同じ操作を繰り返すたびに新しい表示機会になります。パネルを開いている間に届いた新しい吹き出しは、閉じる操作だけでは消しません。通知をDBへ保存する機能ではありません。

隠し方はhide列で指定します。本文・ID・特定アプリ名による特別扱いはありません。

| hide | 吹き出しの動作 |
|---|---|
| auto／空欄 | 背景タップ、または会話を開いて閉じると隠す |
| close | 背景タップでは消さず、会話を開いて閉じると隠す |
| never | 上記の操作では隠さない。画面遷移や新しい通知への交代は妨げない |

いずれも会話を開いている間は吹き出しを隠します。hideはweightや候補の条件を変更しません。通常のscreen案内は画面・条件に従い、閉じた同IDは同画面のpollingで復活しません。操作案内は一度選んだ文言を後からのpollingで再抽選しません。

search_open_failedだけは、パネルを閉じずに会話内の一時発話として表示します。hideを適用せず、永続talk履歴へは追加しません。既に検索中のプレイヤーへ「検索してください」と促さないよう、blocked_linkの台詞を流用しません。

## hook

`hooks`の1行へevent/target/cond/scriptを書きます。処理本文はscriptセルが正本で、別のhooks.tsへ二重に記述しません。idは必要な場合だけ付けられ、省略時は生成します。handlerを自分で宣言せず、セル内に同期処理の本文だけを書いてください。

```ts
state.set("clue_reported", true);
talk.addBlock("guide", "received", { mode: "stay" });
```

セル内ではstate/talk等を直接使えるほか、`context.state`や`context.talk`も使えます。eventは第2引数として参照できます。scriptは型付きhandlerへ生成され、構文検査と`npm run check`の型検査を受けます。await/async/Promise/import/export/fetchを使う非同期scriptは書けません。

needs_ai列は「このhookにAIが必須か」の依存宣言です。trueはAI無効環境へのビルドを拒否し、falseは作者がAIなしの実行経路を用意していることを表します。実行時のAI使用禁止ではありません。実際のAI利用可否は作品全体のfeatures.llmで決まります。

空欄なら直接のllm.extract/screen/match呼出しを調べ、コメント・文字列は除外します。全呼出しにオブジェクトでfallbackを直接指定した場合はfalse相当です。変数・関数alias・任意の条件分岐を完全に解析せず、明示falseと推測が食い違う場合は警告に留めます。AIなしでfallbackのない呼出しへ実際に到達した場合は、既存のサービスエラーになります。旧llm列はneeds_aiへ置換し、併用しないでください。

標準eventのcontentId・attemptedContentId・talkId・attachmentId・callId・formIdは、公開IDからTSVのIDへ変換してhookへ渡します。`event.fields.attemptedContentId`は開けなかった対象、blocked_content_link_openedの`event.contentId`は対象アプリです。作品独自のfieldをIDらしい文字列として推測変換しません。

利用できるイベントは次の通りです。

- `session_started`
- `blocked_content_link_opened`
- `content_repaired`
- `content_opened`
- `content_unlocked`
- `audio_playback_completed`
- `audio_cue_reached`
- `incoming_call_completed`
- `message_link_opened`
- `talk_turn_completed`
- `form_submitted`
- `scheduled_event`

target空欄で全対象にできるeventでは、`*`も同じ意味です。message_link_opened・form_submitted・scheduled_eventには具体的なtargetを指定してください。blocked_content_link_openedとpart_loadedは個別targetか`*`を指定します。

このほか、作品Stageや予約処理から呼ぶ作品固有event IDを定義できます。廃止済みのtalk_sentとscenario_eventは使用できません。

hookからは、状態変数、コンテンツ、アプリ、会話block、ToDo、予約、着信、生成音声、終了演出を操作できます。複数の状態更新は`context.state.apply([...])`へまとめられます。ToDoは定義しただけでは表示されず、`context.todo.add(id)` で表示対象へ加え、完了時に `context.todo.remove(id)` で外します。

`context.talk.addBlock(talkId, blockId)`はTSVのblockを追加し、その瞬間のtemplate値を固定したうえで、talk flowの通常遷移と同じく`from`を追加blockへ進めます。指定できるblockは、指定talkに属する非repeat blockのうち、repeat派生を含む全表示でtemplateを状態変数だけから解決できるものです。別talkのblockや抽出値を必要とするblockは、生成されたhook contextの型で拒否します。会話を続ける場合は、追加先blockを`from`にしたdefault ruleが必要です。`context.talk.addBlock(talkId, blockId, { mode: "stay" })`は、talk flowの`mode=stay`と同様にblockを追加しても`from`と`turnKey`を変更しません。会話位置と無関係な案内、新着、別eventの結果通知には`mode: "stay"`を使います。hook handlerは同期関数として副作用を順番に記録し、PlayerStateと同じcommitへ保存します。

追加先にfrom行がない場合は、[読み取り専用の終点](conversation.md#tsvの列)として投稿不可になります。検索AIも同じ扱いです。会話を止めず案内だけ追加したい場合は`mode: "stay"`を選びます。

hookから検索結果カードだけを検索AIへ追加する場合は、`context.talk.search("search_agent", query)`を使います。これは固定の`search_agent` talkへ結果を追加しますが、talkの`from`と検索入力欄の状態は変更しません。

検索AIの会話履歴を空にする場合は、`context.talk.resetHistory("search_agent")`を使います。履歴の参照先を新しくし、以後の`addBlock`・`search`を番号1から記録します。同じ保存処理内でリセット前に追加した履歴も表示・保存の対象から外します。リセットだけを呼ぶと空の会話になり、読み込み直しても以前の発話は表示しません。`from`と入力欄の表示・可否は維持し、入力状態の表示番号の基準だけを0に戻します。`turnKey`は更新し、リセット前の送信は会話が更新されたものとして受理しません。検索で発見した対象や物語の進行は巻き戻しません。対象は`search_agent`だけで、SMS・チャットには使用できません。

hookから入力状態を変える場合は、SMS、チャット、検索AIのいずれにも次を使用できます。

```ts
context.talk.showInput("guide");
context.talk.hideInput("guide");
context.talk.enableInput("guide");
context.talk.disableInput("guide");
```

show／hideは自由入力composerの表示だけを変え、Quick Replyには影響しません。enable／disableは通常入力、添付、共有、Quick Replyのすべてへ適用します。入力状態だけではfromとturnKeyを変更せず、ほかのtalk effectと同じく記述順にPlayerStateへ反映します。

アプリに属さない単発演出は`context.effect.noise(durationMs?)`、`flash(options?)`、`blackout(options?)`で記録します。複数指定した場合は記述順に再生します。ノイズは既定100ms、上限8秒です。フラッシュと暗転は次のobject形式で、フェードイン、最大強度の維持、フェードアウトを指定します。旧来の数値だけを渡す形式は使用できません。

```ts
context.effect.flash({
  fadeInMs: 30,
  holdMs: 40,
  fadeOutMs: 270,
  intensity: 0.9,
  color: "#fffaf2"
});
context.effect.blackout({
  fadeInMs: 220,
  holdMs: 180,
  fadeOutMs: 300,
  intensity: 1
});
```

object自体と各項目は省略できます。上記がそれぞれの既定値です。`intensity`は0〜1へ補正し、暗転色は黒で固定します。フラッシュの`color`は6桁HEXだけを受け付け、小文字へ正規化します。不正値は`#fffaf2`になります。非有限または欠落した時間は既定値へ戻し、負の時間は補正します。`holdMs`は0まで、必須の`fadeInMs`と`fadeOutMs`は最小16msです。3区間の合計が8秒を超える場合は、両フェードの最小時間を確保したまま比率を保って8秒へ収めます。

複数phaseとdismiss後の遷移を持つ演出は`context.effectSequence.gameOver(reasonMessage?)`または`allClear(appId, contentId, autoplay?)`を使います。effect sequenceは一度のhook実行で最大1件かつ最後の命令です。それ以前のstateやtalk変更はcommitし、同じrequest内の後続hook eventと予約event処理は実行しません。`context.form.deny(error)`だけは入力拒否として全変更と演出を破棄します。`scheduled_event`は応答先が安定しないため、effect、effect sequence、`form.deny`、`genAudio.reject`を使用できません。誤って使用した予定イベントは完了扱いにせず、再実行可能な待機状態へ戻します。

`form.deny`や`genAudio.reject`の理由コードは、認証解除や再試行の命令ではありません。`unauthorized`、`conflict`などと同じ文字列でも、エンジンはHTTPステータスと合わせて区別します。拒否時の表示・終了方法は送信元の仕様に従い、すべての拒否を非致命的に扱うわけではありません。

`content_repaired` と `content_opened` の `target` には、コンテンツID、アプリID、talk IDを指定できます。`content_repaired`は対象が修復された時、`content_opened`は修復hookがeffect sequenceで後続処理を終了した場合を除き、利用可能な対象を開くたびにシナリオで定義したIDで発火します。一覧と詳細を持つアプリでは、詳細に入るたびに発火します（[一覧と詳細](#一覧と詳細)）。hookから修復する場合は`context.content.setState(id, "repaired")`を使います。`content_unlocked` は鍵付きコンテンツだけを対象とするため、コンテンツIDを指定します。

同じevent/targetのhookを原本順に一巡し、各scriptの直前に、先行scriptの更新を反映した最新stateでcondを一度だけ判定します。通過した行を再評価しません。phaseを一段だけ進めたい場合は、一つの分岐またはscript内のif/elseで制御してください。

所属partの初回取得には`part_loaded`を使い、targetへpart名を指定します。新規開始時のbase通知はsession_startedより前です。再開や通常更新では再通知しません。part_loaded内のeffectSequenceは使用できず、必要なら後段の通常完了hookへ置きます。[通知順序と制約](static.md#初期の破損枠とhook)を確認してください。

`context.schedule.after("show_call", 30_000, fields?, instanceId?)`で後続eventを予約でき、`scheduled_event` hookのtargetへ`show_call`を指定します。同じlogical eventを複数instance持つ場合だけ第4引数を使います。`context.incoming.start(id)`で着信を表示し、`markCompleted(id)`で完了済みとして再発火を防ぎます。通話完了時はコアが表示中の着信を閉じ、`incoming_call_completed` eventとcall IDをhookへ渡します。

`schedule.after` のschedule IDは、一度の予約を識別する使い切りIDです。完了したIDの再予約は保存モードをまたいで保証されないため、同じ処理をもう一度予約するときは新しいIDを使ってください。

一つのhook dispatch内だけでなく、コンテンツ修復時の`content_repaired`と`content_opened`など、一度の保存へまとまる複数hookでも同じschedule instance IDを複数操作できません。生成音声も、一度の保存で同じIDを複数回`prepare`しないでください。Cloudflare、AWS、browserのすべてで保存前にauthoring errorとして拒否します。

作品固有UIから`ProjectStageContext.dispatchScenarioEvent`で呼ぶcustom eventだけは、project_constantsの`event.client_callable`へevent IDを改行区切りで指定します。exposureはprivateにします。同じevent名のhookが通常どおり評価されます。音声再生完了、音声cue、着信完了、破損リンク通知はコアUIの標準eventなので指定不要です。予約イベント、メッセージ内リンク、フォーム送信にも指定は不要です。

音声完了、音声cue到達、通話完了などの背景eventと、予定時刻の状態取得は、一時的な通信失敗時に限定回数だけ再送されます。予定eventは失敗時に同じ行を再利用して待機へ戻り、実行中のまま5分以上経過した場合も再実行対象になります。

音声cue・音声完了・通話完了・作品Stageからのeventは、再試行も含めて発生順に送信します。先の通知が通信待ちの間、後の通知は待機します。音源の末尾でも未通知の到達済みcueを処理しますが、ブラウザが背面にある間の演出時刻まで厳密に保証するものではありません。

着信中は予約処理を一時停止し、通話完了後に再開します。クライアントの予定時刻による再取得には500msの最小間隔があるため、予約をミリ秒単位の正確な同期に使わないでください。

一度だけ行う処理には専用の状態変数を用意し、hookの `cond` が実行後に偽になるようにしてください。会話追加、予定登録、生成音声準備などの副作用も同じhook内で行います。外部providerの処理は再実行される可能性があるため、同じ入力を冪等に扱ってください。再送に失敗した場合はゲーム外エラー画面からリロードして復旧します。

## 検証

```sh
npm run scenario:validate
npm run scenario:build
```

LLMを無効にしたシナリオへtype=aiやAI抽出JSONを書いた場合も、ここでエラーになります。matchの語句・正規表現、secret、正規表現抽出はAIなしで使えます。
通常の `npm run check` では、未到達本文を持つWorkerシナリオがクライアントのimport経路へ入っていないことも検査します。
