# ContinuityBoard Studio — v1.0.0 正式配布版

[正式ZIPを入手](ContinuityBoardStudio-v1.0.0.zip) · [SHA-256](ContinuityBoardStudio-v1.0.0.zip.sha256)

[English](README.en.md) · [MIT](LICENSE)

**物語の「時系列」と「提示順」を分け、場面変更の影響を説明する創作作業台。** 漫画・小説・ゲーム台本など単一路線の創作で、回想や後から場面を追加すると、人物が時間的に移動できなかったり、小物の持ち主や状態に矛盾が生まれたりします。作者が宣言した架空場所、参加者、架空の最小移動間隔、小物の開始条件と終了変化を使い、場面時系列に沿って明示的な矛盾と後続の因果を検証します。物語を生成したり文章から意味を推定したりする機能ではありません。

**正式配布版 v1.0.0。実ブラウザ受入ゲート合格。** 開発ZIPの同一実装・同一試験コードで [公式無料標準GitHub Actions](https://github.com/Masanori-Spec/continuity-board-studio/actions/runs/52295723996)（commit e4c4cb217ccc71b1cf86e82876bc362764c939c8、job 161729915338）を実行・成功確認しました。正式版は版情報・文書・証跡・配布ZIP選択workflowのみ変更し、実装・試験・検証ツールはバイト同一。正式ZIP名での公開後CIは再実行が必要（未実行）。スクリーンショット目視、物理端末、他ブラウザ、スクリーンリーダー手動検証は未実施です。

## 起動

無料ローカル環境。Python 3.10以上、一般ブラウザ、テスト時だけNode.js 20以上。実行時の外部ライブラリ、アカウント、外部素材、外部サービス、APIキー不要。

    python3 tools/serve.py

http://127.0.0.1:8766/ を開きます。file:// 直開きではなくローカルHTTPを使用。日本語初期表示、右上でEnglishに切替。保存は同じブラウザプロファイル・originのみ。定期的に完全バックアップを別途保存してください。

## 合成デモ：「プリズム展示会」

完全自作の、非実在・非暴力の折り紙展示物語です。実在の人物・場所・ユーザーの創作設定や秘密は使っていません。

1. **概要**から置換を明示確認して合成デモを読み込む。5場面、架空場所3、架空人物2、小物1、方向別架空間隔3。初期状態は保留3、レビュー待ち2。
2. **世界設定**で場所、人物の初期位置、小物プリズムの初期保持者・状態wrapped/display、方向別架空tickを確認。例：工房→色彩の間の最小間隔4。これは作者の架空設定であり実際の移動時間ではありません。
3. **時系列・場面**で物語内時刻のSVGと提示順カードを比較します。提示順はs3→s1→s2→s4→s5で、展示を眺める場面から回想へ入る設定。提示順交換は物語内時刻を動かしません。
4. **連続性レビュー**でs2の移動不足（間隔1 < 4）、s4の移動不足（0 < 4）、s3の小物UNKNOWN（s2の不成立が由来）を確認。初期の診断packetはそのまま保存できます。
5. **時系列・場面**のs2を6,8)、s4を[12,13)に変更し理由を入力します。これで直接変更2場面、定義据置で因果証跡が改善したs3の間接影響1場面、同一2場面。全3保留が解消、小物は色彩の間のdisplay。提示順は変更不要。
6. **版の比較**で直接・間接・解消と提示順差を確認。**連続性レビュー**で全レビュー待ちを理由付きレビュー。5レビュー済・保留0・最終不明0。
7. **証跡・引渡し**でレビュー済みpacketを保存し、全内容を再構築して検証。完全JSONに世界・基準版・レビュー・監査・状態証跡・時系列/提示順・場面カードが含まれます。診断は診断と明示します。別途バックアップを保管し、基準世界への復元は明示確認します。

## 技術と機能

- 不変ID：架空場所、架空人物初期所在、小物の有限状態・保持者、方向別架空間隔、場面。場所/人物/小物の参照が残ったままの削除は拒否します。
- 場面は整数tickの半開区間[開始,終了)。同じ人物参加・小物使用の重なりを保守的に保留し、境界で終了が先、開始が後。人物の前後場面に宣言した方向別最小間隔を適用、未登録方向は保留。現実の物理移動や時刻最適化はしません。
- 小物は開始時の保持者と状態を要求し、成立した場面の終了時のみ変化が確定。人物・小物の矛盾や同時書込がある時は不明UNKNOWNとして保留し、後続の前提にも由来と原因を伝播。任意順序で勝者を決めません。
- 場面定義・移動証拠・小物の開始/終了状態・矛盾をhash結合。内容変更や因果の変化でレビューをstaleと判定。提示順のみの変化は時系列の整合性レビューを変えません。読者の理解、分岐、脚本の質、文章の意味は検証しません。
- 基準版の世界全体をSHA付き保存し、別々に再計算して直接変更/間接影響/同一/追加/除去/新規保留/解消を表示。基準復元は現レビューを解除し、監査履歴を保持。
- 証跡JSONはすべての場面と状態を含む。全場面の現レビュー一致・保留0・最終UNKNOWN0かつ1場面以上のときのみレビュー済みpacket。それ以外はdiagnostic。改変されたreportやmanifestの自己整合SHAだけで成功にしない、独立再構築検証。
- ローカルIndexedDBの一回のreadwrite transactionで現在と直前snapshotを保存。読み込み時のhashから競合検出、別タブを自動上書きせず未保存バックアップと再読込。復元/置換は確認。SHAは署名や真正性・暗号化ではありません。
- 日英7画面、構造入力、SVG時系列・双順序、因果説明、キーボード操作とラベル、局所スクロール。外部フォント・素材なし。ユーザー入力をHTMLとして解釈しない厳格CSP。

## 合格済み検証実績（開発ZIPと同一の実装・試験）

- Node22 tests PASS（半開境界、非隣接重複、方向未宣言、開始状態不一致、不明伝播、同時書込、stale、基準復元、snapshot SHA/競合、7画面×2言語×空/保留/レビュー済の仮想DOMラベル、SVG等）。
- 独立Python：26合成packet（diagnostic16、reviewed10）・133場面記録を再構築し、全ファイルとmanifest一致。reportを書き換えmanifest SHAも整合するよう更新しても独立再構築が拒否。
- 500場面（モデル上限）の合成性能・独立偶奇状態oracle（Node、実ブラウザではない）：500件開始/終了状態、由来、interval一致、レビュー済500、保留0、最終side_a。1回の実測 analysis125ms、review+analysis120ms、packet compile125ms、803,599B。実機/入力により変動。
- HTTP13 exact bytes + CSP/Referrer/DNS/Content-Type PASS。実Chromium 151.0.7922.34（検証済開発ZIP）で10チェック合格。世界編集・参照削除拒否、時系列/提示順、因果、実診断/レビューpacketと独立Python再構築、stale、実隔離context/previous/競合、7画面×2言語×4幅56ケース、14アクセシブル名称・表スクロールキーボード操作、500場面独立oracle（500レビュー・保留0、最終side_a、実測39/28/39ms、803,599B）、外部試行/送信・ページエラー0。時間は機器・入力に依存。[実測証跡 (ZIP: ContinuityBoardStudio/docs/evidence/browser-e2e-verified.json)・受入ゲート (ZIP: ContinuityBoardStudio/docs/CI-BROWSER-GATE.md)。

再現:

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/demo-diagnostic.json
    python3 tools/verify_packet.py examples/demo-reviewed.json
    python3 tools/check_http.py
    node --input-type=module -e 'import {performanceExperiment} from "./tests/browser-perf.js"; console.log(JSON.stringify(await performanceExperiment()))'

既に導入済みの公式Chromiumを用いた実ブラウザ受入：

    CONTINUITYBOARD_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/continuityboard-browser

[公式標準無料runner用CI](.github/workflows/browser-ci.yml)は公開repositoryのみ、ubuntu-24.04、contents:read、20分timeout、cache/artifactアップロード/有料runnerなし。公式Playwright1.62.0とChromium、正式ZIP完全SHA・manifest・root/同梱workflow一致をチェックし実行します。

## 対応範囲と限界

単一路線の作者が登録した架空制約のみ。実人物、実在場所、現実移動、物理制御、人員配置、撮影最適化、分岐網羅、読者知識、時系列の自動提案、現実の安全、物語品質は対象外。前後の重なりや未登録移動間隔があるなら診断保留し、勝手な補完はしません。人物移動は宣言した隣接場面の区間だけの照合で、過去の矛盾があれば物語全体は保留。現実世界の連続運動をモデル化しません。作者が記述しなかった小物状態や行為は検証できません。

架空場所/人物各64、小物128・各状態20、方向間隔4096、場面500、各参加者12、開始前提/終了変化各20、tick0..100000、監査10000、完全矛盾証拠6000（超過時は分析拒否、部分結果を合格としない）、バックアップ20MiB、packet40MiB。表示図24場面、双順序カード先頭30、表先頭100でも全選択欄と証跡には全場面を保持。任意の悪意あるファイルを安全に解析するセキュリティ製品ではありません。

SHAは内容整合性で、正しい作者・事実・署名の証明ではありません。原本/レビュー理由/診断もpacketやbackupに残ります。暗号化なし、ローカル保存が消去される可能性あり。実データ、秘密、個人情報は入力せず、合成・非機密の架空設定のみ。需要・WTP、他製品互換性、実デバイス、法令適合は未検証です。

設計 (ZIP: ContinuityBoardStudio/docs/ARCHITECTURE.md) · 公式資料・既存作との差 (ZIP: ContinuityBoardStudio/docs/PRIMARY-SOURCES.md) · 診断packet (ZIP: ContinuityBoardStudio/examples/demo-diagnostic.json) · レビュー済packet (ZIP: ContinuityBoardStudio/examples/demo-reviewed.json)
