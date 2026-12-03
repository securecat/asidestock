# Accessibility

Last updated: 2026-12-03

## Priorities and Goals

This statement covers:

- The asidestock panel shown on claude.ai
- The buttons asidestock places in Claude's replies, in place of the JSON blocks it has picked up

For the UI, we target WCAG 2.2 Level AA, and we treat it as a minimum, not a ceiling. Some of our own rules are stricter than AA (see [Contributor Expectations](#contributor-expectations)).

## Supported Environments

- Browser: Google Chrome with Tampermonkey
- Operating systems: Windows
- Screen readers: NVDA, Narrator, PC-Talker

## Known Limitations

- The panel stays in a fixed position on the screen, so it can cover the element that has focus on the claude.ai page. If this happens, collapse the panel with the "−" button at the left end of its header, or move it to another corner with the "Move panel" button at the bottom of the panel.
- The panel is added at the end of the page, so pressing Tab reaches it only after all of claude.ai's own controls. With a screen reader, you can jump to it with landmark navigation: it is a complementary landmark named "asidestock".
- Changes to the panel are not announced. Instead, where Claude's reply contained a JSON block, asidestock leaves a button that says what was added or updated. Pressing it shows or hides the original JSON.
- asidestock works by reading and changing the claude.ai page. When claude.ai changes its page, asidestock may stop working correctly until it is updated.

## Reporting Accessibility Barriers

Please report barriers through [GitHub Issues](https://github.com/securecat/asidestock/issues). You can write in English or Japanese.

The following details help us, but all of them are optional:

- What you were trying to do
- The screen or feature you were using
- What happened, and what you expected
- Your OS, browser version, and asidestock version
- Any assistive technology you use, such as a screen reader

You don't need to tell us about any disability. Screenshots and recordings are not required.

## Response Process

asidestock is developed by an individual, so we can't promise a deadline for replies or fixes. We will respond as quickly as we can.

- We will reply on the issue once we've seen your report
- If there is a workaround, we will share it
- Before releasing a fix, we may ask you to confirm that it works for you
- Fixes are recorded in [CHANGELOG.md](https://github.com/securecat/asidestock/blob/main/CHANGELOG.md)

## Contributor Expectations

These expectations apply equally to human contributors and coding agents.

When you change the UI:

- Use native form controls (`<input>`, `<select>`, `<textarea>`). Don't use `<div>` or `<span>` as buttons; use `<button>` for actions on the page and `<a>` for navigation
- Don't use the `disabled` attribute
- Don't remove focus indicators (no `outline: none`)
- Don't remove link underlines
- Keep text contrast at 7:1 or higher for body text and 4.5:1 or higher for secondary text, in both light and dark themes
- Keep non-text elements, such as borders and icons, at 3:1 or higher against adjacent colors
- Don't apply `opacity` to elements that need contrast
- Use a minimum font size of 16px for Japanese and 14px for English
- Use `font-family: sans-serif` (don't use `system-ui`)
- Don't dismiss status messages automatically
- Don't add anything that moves on its own, such as auto-scrolling

After the change, check that everything can be operated with a keyboard alone, and that a screen reader reads the content correctly.

In this project, also note the following:

- Add every piece of text shown in the UI, including `aria-label` and `title`, to both `ja` and `en` in `STR`
- Keep a way to do everything without dragging. Moving the panel by dragging must stay possible with the "Move panel" button as well
- The buttons placed in Claude's replies are inside the claude.ai page, not inside the panel's Shadow DOM. They inherit the page's colors and fonts, so don't give them fixed colors

## Ownership and Maintenance

This statement is maintained by the maintainer, securecat. We update it when we add features or when the tested environments change.

## Feedback on This Statement

Suggestions about this statement or our approach to accessibility are also welcome through [GitHub Issues](https://github.com/securecat/asidestock/issues).

---

# アクセシビリティ

最終更新：2026-12-03

## 優先事項と目標

この文書が対象とするのは、次のとおりです。

- claude.ai の画面に表示する asidestock のパネル
- Claude の返答の中で、asidestock が拾った JSON ブロックの代わりに置くボタン

UIは WCAG 2.2 のレベル AA を目標とし、これを上限ではなく下限と考えています。AAより厳しい独自の基準もあります（[貢献者への期待](#貢献者への期待)を参照）。

## 対応している環境

- ブラウザ：Google Chrome（Tampermonkey を使用）
- OS：Windows
- スクリーンリーダー：NVDA、ナレーター、PC-Talker

## 既知の制限

- パネルは画面の決まった位置に固定して表示するため、claude.ai の画面でフォーカスのある要素を覆ってしまうことがあります。その場合は、パネルのヘッダーの左端にある「−」ボタンでたたむか、パネルのいちばん下にある「パネル移動」ボタンで別の隅へ動かしてください。
- パネルはページの末尾に追加されるため、Tab キーでは claude.ai 側のすべての操作要素の後にたどり着きます。スクリーンリーダーでは、ランドマークのナビゲーションで移動できます。パネルは「asidestock」という名前の補足（complementary）ランドマークです。
- パネルの内容が変わっても、読み上げで通知はしません。その代わりに、Claude の返答の中で JSON ブロックがあった場所に、何を追加・更新したかを示すボタンを残します。押すと元の JSON を表示／非表示にできます。
- asidestock は claude.ai の画面を読み取り、書き換えて動いています。claude.ai の画面が変わると、asidestock が更新されるまで正しく動かなくなることがあります。

## アクセシビリティの問題を報告する

問題は [GitHub Issues](https://github.com/securecat/asidestock/issues) で報告してください。日本語でも英語でも構いません。

次のことを書いてもらえると助かりますが、どれも任意です。

- 何をしようとしていたか
- 使っていた画面や機能
- 何が起きたか、どうなると思っていたか
- OS、ブラウザのバージョン、asidestock のバージョン
- 使っている支援技術（スクリーンリーダーなど）

障害の有無や内容を書く必要はありません。スクリーンショットや録画も必須ではありません。

## 対応の流れ

asidestock は個人で開発しているため、返信や修正の期限はお約束できません。それでも、できるかぎり早く対応します。

- 報告を確認したら、Issue で返信します
- 回避策があれば、お知らせします
- 修正をリリースする前に、問題が解消したかどうかの確認をお願いすることがあります
- 修正の内容は [CHANGELOG.md](https://github.com/securecat/asidestock/blob/main/CHANGELOG.md) に記載します

## 貢献者への期待

ここに挙げることは、人間の貢献者にもコーディングエージェントにも、同じように求めます。

UIを変更するときは、次を守ってください。

- フォームにはネイティブの要素（`<input>`・`<select>`・`<textarea>`）を使う。`<div>` や `<span>` をボタンの代わりにしない。画面内の操作には `<button>`、ページの移動には `<a>` を使う
- `disabled` 属性を使わない
- フォーカスインジケーターを消さない（`outline: none` を使わない）
- リンクの下線を消さない
- テキストのコントラスト比は、本文で 7:1 以上、補足的なテキストで 4.5:1 以上にする。ライトテーマとダークテーマのそれぞれで満たす
- 境界線やアイコンなど、テキスト以外の要素も、隣り合う色に対して 3:1 以上にする
- コントラストが必要な要素に `opacity` を使わない
- 文字サイズは、日本語で 16px 以上、英語で 14px 以上にする
- `font-family` は `sans-serif` にする（`system-ui` は使わない）
- ステータスメッセージを自動で消さない
- 自動スクロールなど、ひとりでに動くものを作らない

変更したあとは、キーボードだけですべて操作できること、スクリーンリーダーで内容が正しく読み上げられることを確認してください。

このプロジェクトでは、次のことにも注意してください。

- UIに表示する文言は、`aria-label` や `title` も含めて、すべて `STR` の `ja` と `en` の両方に追加する
- ドラッグしなくてもすべての操作ができるようにしておく。ドラッグでのパネルの移動は、「パネル移動」ボタンでもできる状態を保つ
- Claude の返答の中に置くボタンは、パネルの Shadow DOM の中ではなく、claude.ai のページの中にある。色や文字はページから受け継ぐので、固定の色を付けない

## 責任者と保守

この文書は、メンテナーの securecat が管理しています。機能を追加したときや、動作を確認した環境が変わったときに更新します。

## この文書へのフィードバック

この文書やアクセシビリティへの取り組み方についての提案も、[GitHub Issues](https://github.com/securecat/asidestock/issues) で受け付けています。
