# asidestock

A Tampermonkey userscript that adds a panel to Claude's chat and automatically notes down the options and approaches Claude suggests.

## Usage

1. Copy `prompts/preferences.en.md` (or `preferences.ja.md` for Japanese) into the instructions field in Claude's settings.
2. Set up the Tampermonkey extension for Chrome. In Chrome's "Manage extensions", open Tampermonkey's "Details" and turn on "Allow User Scripts".
3. Open this link, [Install asidestock.user.js](https://raw.githubusercontent.com/securecat/asidestock/main/userscripts/asidestock.user.js), and press "Install" on Tampermonkey's installation screen. (After installation, it updates automatically when a new version is released.)
4. When Claude suggests several options or approaches in a chat, the panel is updated automatically.

## Accessibility

See [ACCESSIBILITY.md](docs/ACCESSIBILITY.md) for supported environments, known limitations, and how to report barriers.

## Changelog

### [1.1.0] - 2026-12-03

#### Added

- A position button at the right end of the panel header. Each press moves the panel to the next corner (top left → top right → bottom right → bottom left), so you can move it without dragging.

#### Changed

- Made the panel text larger (16px in Japanese, 14px in English) and switched the font to the browser's sans-serif font.
- Moved the collapse button to the left end of the panel header.

#### Fixed

- Fixed the panel being hidden under claude.ai's side menu after a change to claude.ai.
- The badges that replace JSON blocks in the chat are now buttons, so they can be operated with a keyboard, and screen readers announce whether the JSON is shown.
- Made it easier to see when the pointer is over a button: the button's border now becomes thicker or appears.

See [CHANGELOG.md](CHANGELOG.md) for the full history.

---

# asidestock

Claudeのチャット中に、複数の案や方針が提示された場合に自動でメモするパネルを生成するTampermonkeyユーザースクリプトです。

## 使い方

1. `prompts/preferences.ja.md` (英語環境の場合は `preferences.en.md` のほう) を、Claude の「設定 > マイ Claude > 指示」のテキストフィールドに入力します。
2. Chrome 拡張機能の Tampermonkey をセットアップします。Chrome の「拡張機能を管理」から Tampermonkey の「詳細」を開き、「ユーザー スクリプトを許可」をオンにしてください。
3. このリンク [asidestock.user.js をインストール](https://raw.githubusercontent.com/securecat/asidestock/main/userscripts/asidestock.user.js) を開いて Tampermonkey のインストール画面から「インストール」を押下します。（インストール後は、新しいバージョンが公開されると自動で更新されるようになります）
4. Claude とのチャット中に、複数の案や方針が提示されると自動でパネルの内容が更新されるようになります。

## アクセシビリティ

対応している環境、既知の制限、問題の報告方法は [ACCESSIBILITY.md](docs/ACCESSIBILITY.md) を参照。

## 更新履歴

### [1.1.0] - 2026-12-03

#### 追加

- パネルのヘッダーの右端に位置ボタンを追加。押すたびにパネルが次の隅（左上→右上→右下→左下）へ移動するので、ドラッグしなくても動かせる。

#### 変更

- パネルの文字を大きく（日本語 16px、英語 14px）し、フォントをブラウザのゴシック体（sans-serif）に変更。
- たたむボタンを、パネルのヘッダーの左端に移動。

#### 修正

- claude.ai の画面変更により、パネルが左メニューの下に隠れるようになっていた問題を修正。
- チャット内で JSON ブロックの代わりに表示するバッジをボタンにし、キーボードで操作でき、JSON の表示／非表示の状態がスクリーンリーダーで読み上げられるようにした。
- ボタンにポインターを重ねたときに、枠線が太くなる・現れるようにして、変化に気づきやすくした。

全履歴は [CHANGELOG.md](CHANGELOG.md) を参照。
