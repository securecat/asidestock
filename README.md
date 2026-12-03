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

### [1.1.1] - 2026-12-03

#### Changed

- Moved the position button out of the panel header, where it was easy to press by mistake. It is now a "Move panel" button at the right end of the bottom row of the panel, next to the last "+ Add option" button.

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

### [1.1.1] - 2026-12-03

#### 変更

- うっかり押しやすかったため、位置ボタンをパネルのヘッダーから外した。代わりに「パネル移動」ボタンとして、パネルのいちばん下の行（最後の「＋ 案を足す」の右）に置いた。

全履歴は [CHANGELOG.md](CHANGELOG.md) を参照。
