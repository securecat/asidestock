# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.1.1] - 2026-12-03

### Changed

- Moved the position button out of the panel header, where it was easy to press by mistake. It is now a "Move panel" button at the right end of the bottom row of the panel, next to the last "+ Add option" button.

## [1.1.0] - 2026-12-03

### Added

- A position button at the right end of the panel header. Each press moves the panel to the next corner (top left → top right → bottom right → bottom left), so you can move it without dragging.

### Changed

- Made the panel text larger (16px in Japanese, 14px in English) and switched the font to the browser's sans-serif font.
- Moved the collapse button to the left end of the panel header.

### Fixed

- Fixed the panel being hidden under claude.ai's side menu after a change to claude.ai.
- The badges that replace JSON blocks in the chat are now buttons, so they can be operated with a keyboard, and screen readers announce whether the JSON is shown.
- Made it easier to see when the pointer is over a button: the button's border now becomes thicker or appears.

## [1.0.1] - 2026-11-30

### Fixed

- Changed the default panel position to the top left. If you have ever dragged the panel, that position is saved, so double-click the panel header once to return it to the default position.

## [1.0.0] - 2026-11-21

### Added

- Initial release

---

# 更新履歴

このファイルには、プロジェクトのすべての重要な変更が記録されています。

形式は [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に準拠し、
バージョン管理は [Semantic Versioning](https://semver.org/lang/ja/) に従います。

## [1.1.1] - 2026-12-03

### 変更

- うっかり押しやすかったため、位置ボタンをパネルのヘッダーから外した。代わりに「パネル移動」ボタンとして、パネルのいちばん下の行（最後の「＋ 案を足す」の右）に置いた。

## [1.1.0] - 2026-12-03

### 追加

- パネルのヘッダーの右端に位置ボタンを追加。押すたびにパネルが次の隅（左上→右上→右下→左下）へ移動するので、ドラッグしなくても動かせる。

### 変更

- パネルの文字を大きく（日本語 16px、英語 14px）し、フォントをブラウザのゴシック体（sans-serif）に変更。
- たたむボタンを、パネルのヘッダーの左端に移動。

### 修正

- claude.ai の画面変更により、パネルが左メニューの下に隠れるようになっていた問題を修正。
- チャット内で JSON ブロックの代わりに表示するバッジをボタンにし、キーボードで操作でき、JSON の表示／非表示の状態がスクリーンリーダーで読み上げられるようにした。
- ボタンにポインターを重ねたときに、枠線が太くなる・現れるようにして、変化に気づきやすくした。

## [1.0.1] - 2026-11-30

### 修正

- パネルのデフォルト表示位置を左上に変更。なお、一度でもドラッグして動かしているとその位置が保存されているため、一度ヘッダーをダブルクリックしてデフォルトに戻すこと。

## [1.0.0] - 2026-11-21

### 追加

- 初回リリース
