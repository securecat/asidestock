# asidestock

claude.ai のチャット画面を監視し、Claude の返答に含まれる決まった形式の JSON コードブロックを拾って、
「案メモ」パネル（ユーザー用の小さな ToDo 風メモ）に表示するユーザースクリプト。
Claude が複数の案・方針を提示したとき、長い会話の途中でも各案の中身をすぐ確認できるようにするのが目的。

## 構成

- `userscripts/asidestock.user.js` … 本体（Tampermonkey 用、1ファイル完結、ビルドなし）
- `prompts/preferences.ja.md` / `prompts/preferences.en.md` … ユーザーが Claude の設定（指示）欄に貼るプロンプト。記法の約束事
- `README.md` … 導入手順

## 記法（Claude が出力するもの）

- 案リストの定義: `{"kind":"options","set":"<id>","title":"...","items":[{"id":"A","title":"...","desc":"..."}]}`
- 操作: `{"kind":"options-op","set":"<id>","focus":"B","done":["A"],"undone":[...],"add":[...]}`（必要なキーだけ）
- 判定はコードブロックの言語タグではなく、JSON 内の `kind` で行う（claude.ai の DOM で言語タグが確実に取れるか分からないため）
- プロンプトの重要な約束: **JSON は本文の写しであって代わりではない**。本文の説明を省かせないこと（拡張のない環境、例えばスマホアプリでは JSON は読めない）
- 記法を変えるときは、スクリプトと `preferences.ja.md` / `preferences.en.md` の3つを必ずそろえて更新する

## 実装上の設計判断

- パネルは Shadow DOM 内に描画（ページのスタイル干渉を避けるため）。ホストは `div#asidestock-host`、中身は `aside#asidestock-panel`（補足ランドマーク。`aria-labelledby` はタイトルの span のみを指し、件数は名前に含めない）
- 状態は会話 ID（URL の `/chat/<uuid>`）ごとに `GM_setValue('conv:<id>')` へ保存。パネル位置などの UI 状態は `ui` キー
- 一度反映したブロックは「`JSON.stringify(obj)` のハッシュ + 同一内容の出現順」をキーに `applied` に記録し、リロード時に二重適用しない
- ユーザーが手で編集したタイトル・説明（`edited` / `titleEdited`）は、Claude が同じ案を出し直しても上書きしない
- ストリーミング中は MutationObserver をデバウンス（600ms）し、JSON が完全にパースできたときだけ反映する
- `HIDE_RAW_BLOCKS` が true のとき、チャット内の JSON ブロックを畳んでバッジに置き換える。React 管理下の DOM に手を入れる、いちばん壊れやすい箇所
- 表示言語は `navigator.languages[0]` が日本語なら ja、それ以外は en。文言はすべて `STR` に集約し、`aside` に `lang` を付ける
- デフォルト表示位置は左上（左 16px・上 72px）。右上だと本文にかぶるため。ヘッダーのダブルクリックで定位置に戻る
- ドラッグの代替として、ヘッダーの位置ボタンで四隅（左上→右上→右下→左下）を巡れる（WCAG 2.5.7）。隅は `ui.corner`、ドラッグした位置は `ui.pos` に保存し、`ui.pos` があればそちらを優先
- 文字サイズは日本語 16px・英語 14px を下限とし、`:lang(ja)` で切り替える。補足のテキストも小さくしない
- チャット内のバッジは `<button>`（`aria-expanded` 付き）。claude.ai のページ内に置くので、色と文字はページから受け継ぐ

## リリース

- 変更を push するときは `@version` を必ず上げる（上げないと Tampermonkey の自動更新が走らない）
- `@updateURL` / `@downloadURL` は `main` ブランチの `userscripts/asidestock.user.js` の raw URL。**このファイルの場所は動かさない**（既存ユーザーの自動更新が切れる）

## 安全面の方針

Claude の出力をきっかけにスクリプトが動く構造なので、Claude が読み込んだ外部の文章に同じ形式の JSON が仕込まれる可能性がある（プロンプトインジェクション）。
現状は「パネルに表示するだけ」なので影響は小さい。送信・外部通信・保存先の変更など副作用のある機能を足す場合は、必ずユーザーの確認を挟む設計にすること。

## 今後の構想（未着手）

- Chrome 拡張版（サイドパネル化、`chrome.storage` への移行。監視ロジックは流用できる見込み）。作る場合は `extension/` を `userscripts/` と並べる
- パネルの状態を Claude に伝える仕組み。候補は「送信時に自動で一行添える」「ボタンを押したときだけ要約を入力欄に挿入する」「伝えない」の3つで、ボタン方式が有力
- 同じ仕組みで別のアプリ（用語集、決定事項ログなど）を増やすシリーズ展開。シリーズ名は未定

## 注意

このファイルは claude.ai 上での開発時の会話をもとに書いたもの。実際のコードと食い違う箇所があれば、コードを正として、このファイルを直すこと。
