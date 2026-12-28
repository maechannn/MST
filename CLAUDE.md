# MineSweeTory（旧名 Ours Sweeper）

2人対戦のオンライン・マインスイーパ。Node.js（Express + Socket.IO）のサーバー1本と、HTML 1枚のクライアントで動く。
研究用の実験サーバー（Solo / Co-op / VS）と、実験ログの分析レポートも同じフォルダにある。論文は `EC2026_jirai.pdf`。

## 構成
| 部分 | サーバー | クライアント | ポート |
|---|---|---|---|
| 遊び版 | `server.js`（`npm start`） | `public/index.html` | 3000 |
| 実験版 | `experiment-server.js`（`npm run start:exp`） | `public-exp/index.html` | 3001 |
| 分析レポート | `analysis/serve.js`（静的配信だけ） | `analysis/report.html` | 4321 |

- キャラ画像は `public/characters/*.png`（6色）。実験版も `/characters` でここを参照している
- サーバーが盤面と判定を全部持ち、クライアントは Socket.IO のイベントを送受信して描画するだけ（盤面の地雷位置はクライアントに送らない）
- ビルド工程なし。ファイルを直したらサーバーを再起動するだけ

## 遊び版（server.js / public/index.html）
- 流れ: ルーム作成/参加（ホストは p1）→ ルール選択 → ステージ選択 → 色選択 → カウントダウン → プレイ → 結果画面
- ルール: `standard` / `itemChaos`（アイテムあり）/ `deathmatch`（地雷1回で即負け）/ `turn`（Turn Battle）
- Turn Battle: standard と同じで、開けるのだけ交互（1ターン1回、連鎖で開いた分も全部その人の得点）。先攻はランダム。地雷を踏むとターン終了で、相手の次のターンは5回連続で開けられる（`TURN_DIGS_AFTER_BOMB`）。旗は相手のターン中も立てられる。地雷を踏んでも5秒の操作停止はなし。ターンの制限時間はなし。ファイナルカウントダウンもなしで、安全マスを全部開けるまで続く
- ステージ: A 30×30・地雷150 / B 25×25・100 / C 20×20・60 / D 15×15・34（D はデモモード専用）（`STAGES`）
- デモモード（展示用、ホストが切り替え）: ルール選択を飛ばして Standard 固定
- リプレイ: サーバーが送ったイベントを `bcast` / `toPlayer` で記録し、直近の完走試合を `/replay` で再生（`public/replay.js`）。**全員に送るイベントは `io.to().emit` ではなく `bcast` を使う**（使わないとリプレイに残らない）
- 効果音・BGM は `public/sounds/`（`AUDIO.play` / `AUDIO.playBgm`）
- 得点: 開けたマス数 − 地雷1回につき10点（deathmatch は減点なし）。安全マスの残りが10以下になると30秒のファイナルカウントダウン
- アイテム（`ITEM_PROBS`）: mine_detector 60 / flag_thief 20 / barrier 10 / mine_detector_ex 10（重み）
- 開始時に一番大きく連鎖して開く0マスを自動で開ける（`findAutoOpenPosition`）

## 実験版（experiment-server.js / public-exp/index.html）
- 研究テーマ: 競争の要素がマインスイーパの論理的な判断をどう変えるか。参加者12人（6ペア）が Solo・Co-op・VS を全部プレイして行動を比べる
- アイテム・バリア・deathmatch は無し
- モード: `solo` / `coop` / `vs`。盤面は固定パターン A/B/C（20×20・地雷60、`FIXED_BOARDS`）か `random`
- 操作ログ（action_log: timestamp,playerId,actionType,row,col,result）とマウスログ（mouse_log: timestamp,playerId,x,y）を CSV でダウンロード
- 実験データは `game_data/<参加者番号> <実施順>/` に保存済み（001〜012）

## 分析（analysis/）
- `node analysis/build.js` で `game_data/` の CSV を読み、`report.template.html` に埋め込んで `report.html` を作る
- `build.js` の `FIXED_BOARDS` は `experiment-server.js` からのコピー。**固定盤面を変えたら両方そろえる**

## 注意
- 遊び版と実験版はコードが別々（共通化されていない）。片方を直してももう片方には反映されない。実験データとの比較が崩れるので、実験版は頼まれない限り触らない
- 動作確認は `.claude/launch.json` の `main` / `experiment` / `analysis` を preview で起動する。対戦は2人必要なので、ブラウザのタブを2つ開いて片方でルーム作成、もう片方で参加する

## 言語
ユーザーとの会話は日本語（カジュアル）。
