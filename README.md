# TaskBarLauncher：タスクバーから 1 クリックでアプリを開く Windows 用ランチャー

TaskBarLauncher は、タスクバーに固定したアイコンから、よく使うアプリをすぐに開ける無料のランチャーです。
アイコンを押すと、スマホのフォルダーのような小ウィンドウがタスクバーの上にふわっと開きます。アプリを選ぶと起動し、小ウィンドウは自動で閉じます。

開発: Keyaki Software　／　バージョン: 1.0.1　／　対応 OS: Windows 10 / 11

[English](#english)

![TaskBarLauncher：タスクバーのアイコンを押すと、登録したアプリが小ウィンドウに並んで開く](docs/images/ja-launch.png)

## 入手方法

### Microsoft Store 版（おすすめ）

<a href="https://apps.microsoft.com/detail/9MSRL857B7BF?hl=ja-jp&gl=JP&ocid=pdpshare"><img src="https://get.microsoft.com/images/ja%20dark.svg" alt="Microsoft Store から入手" width="200"></a>

インストールや更新はストアが行います。新しいバージョンも自動で届きます。

### このリポジトリの版（インストール不要）

ストアを使えない環境向けの版です。インストールせずに使えます。

1. [ここから ZIP をダウンロード](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/archive/refs/heads/main.zip)します（このページ右上の「Code」→「Download ZIP」と同じものです）。
2. ZIP を右クリック →「プロパティ」→ 下の「許可する」にチェックを入れて「OK」を押します（起動時の警告を減らせます）。
3. ZIP を展開し、中の **`TaskBarLauncher` フォルダー**を、ずっと置いておく場所に移します（タスクバーに固定したあとで移動すると、開けなくなります）。
4. `TaskBarLauncher` フォルダーの `TaskBarLauncher.exe` を起動し、小ウィンドウの「固定する」を押して、Windows の確認画面で許可します。

- `TaskBarLauncher.exe` は同じフォルダーのファイルを使って動きます。**exe だけを取り出さず、フォルダーごと**置いてください。
- 初めて起動したときに「Windows によって PC が保護されました」と表示された場合は、「詳細情報」→「実行」を押してください。
- 「固定する」で固定できない場合（Windows 10 や、更新していない Windows 11 など）は、`TaskBarLauncher.exe` を右クリックして「タスクバーにピン留めする」を選んでください。見当たらないときは「その他のオプションを確認」の中にあります。

#### 更新

自動では更新されません。小ウィンドウの空いている所を右クリック →「TaskBarLauncher を終了」で終了してから、新しいバージョンを同じ手順でダウンロードし、`TaskBarLauncher` フォルダーを同じ場所に上書きしてください。登録したアプリは別の場所に保存されているので、そのまま引き継がれます。

#### アンインストール

1. タスクバーのアイコンを右クリックして、ピン留めを外します。
2. 小ウィンドウの空いている所を右クリック →「TaskBarLauncher を終了」で終了し、`TaskBarLauncher` フォルダーを削除します。
3. スタートメニューに TaskBarLauncher が残っている場合は、`%APPDATA%\Microsoft\Windows\Start Menu\Programs` の `TaskBarLauncher` を削除します。
4. 登録内容も消す場合は、`%LOCALAPPDATA%\Keyaki Software\TaskBarLauncher` フォルダーを削除します。

## 使い方

| したいこと | 操作 |
|---|---|
| 開く・閉じる | タスクバーのアイコンを押す。閉じるのは「×」、外側のクリック、Esc でもできます |
| アプリを登録する | 「＋」でファイルを選ぶ。または、鉛筆ボタンを押してから、デスクトップなどのファイルやフォルダーをドラッグする。つかんだままタスクバーのアイコンの上で少し待つと、小ウィンドウが開きます |
| 探す | 開いてそのまま名前を打つと、打つたびに絞り込みます。Enter で先頭のものを開き、Esc で検索をやめます |
| 拡張子で絞り込む | 検索欄の横のじょうごのボタンで種類を選ぶ（2 種類以上登録すると出ます）。検索欄に「.pdf」のように打っても絞り込めます |
| 並べ替える | アイコンをつかんで動かす |
| 登録を外す | 鉛筆ボタンを押して「×」。または右クリック →「登録を外す」（アプリ自体は消えません） |
| まとめて外す | 鉛筆ボタン → ごみ箱のボタン。検索や絞り込みの途中なら、見えているものだけを外します。確認が出て、外したあとも小ウィンドウを閉じるまでは「元に戻す」で戻せます |
| 見た目と並び順を変える | 歯車のボタン（設定）で、テーマ、アイコンの大きさ、並び順（手動・名前順・よく使う順）を選べます |
| 名前を変える | 右クリック →「名前を変更」 |
| 終了する | 小ウィンドウの空いている所を右クリック →「TaskBarLauncher を終了」 |

| ドラッグで登録 | 並べ替えと整理 |
|---|---|
| ![アプリやショートカットを小ウィンドウにドラッグして登録](docs/images/ja-add.png) | ![ドラッグで並べ替え、「×」で登録を外す](docs/images/ja-edit.png) |

- 起動している間は、タスクバーにいつもアイコンが出ています。「固定する」を押しておくと、パソコンを再起動したあとも残ります。
- 編集中と、まだ何も登録していないときは、外側をクリックしても閉じません（デスクトップなどからドラッグできるようにするためです）。「×」で閉じてください。
- 登録できるのは、アプリ、ショートカット、文書や画像などのファイル、フォルダーです。フォルダーはドラッグで登録します。ゲームのショートカットも登録できます。
- ショートカットは写しを保存するので、元のショートカットを消しても使えます。
- 配色は Windows のライトモード・ダークモードに合わせて切り替わります。表示は日本語と英語に対応しています。

## 動作環境

- Windows 10（バージョン 2004 以降）／ Windows 11、64 ビット版
- .NET などを別に入れる必要はありません

## プライバシー

- 登録内容は、パソコン内の `%LOCALAPPDATA%\Keyaki Software\TaskBarLauncher` にだけ保存します。外部に送ることはありません。
- 広告はありません。

## 不具合のご報告・ご要望

[Issues](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/issues) からお寄せください。

開発を応援していただける場合は、[Ko-fi](https://ko-fi.com/keyaki_software) からご支援いただけます（小ウィンドウの歯車のボタン →「開発を支援（Ko-fi）」からも開けます）。

## 利用条件

- TaskBarLauncher は無料で利用できます。
- 本ソフトウェアの逆コンパイル、逆アセンブル、その他のリバースエンジニアリングを禁止します（適用される法律で明示的に認められる範囲を除きます）。
- 本ソフトウェアは現状有姿で提供され、Keyaki Software は本ソフトウェアの使用によって生じたいかなる損害についても責任を負いません。
- 本ソフトウェアが利用しているオープンソースソフトウェアのライセンスは、`TaskBarLauncher\THIRD_PARTY_LICENSES.txt` で確認できます。

© Keyaki Software. Windows は Microsoft グループの企業の商標です。画像に写っているアプリは架空のものです。

---

## English

TaskBarLauncher is a free launcher for Windows that lives on your taskbar. Click its icon and your favorite apps pop up in a small window, like a folder on a phone. Pick one and it starts, and the window closes by itself.

![TaskBarLauncher: click the taskbar icon and your apps pop up](docs/images/en-launch.png)

### Get TaskBarLauncher

**Microsoft Store (recommended)** — installs and updates automatically:

<a href="https://apps.microsoft.com/detail/9MSRL857B7BF"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

**Portable version (this repository)** — no installation required:

1. [Download the ZIP](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/archive/refs/heads/main.zip).
2. Right-click the ZIP, choose Properties, check "Unblock" and click OK.
3. Extract it and move the whole `TaskBarLauncher` folder to where you want to keep it. If you move it after pinning, the pinned icon stops working.
4. Run `TaskBarLauncher.exe` in that folder, press the pin button in the window and allow it when Windows asks.

If Windows shows "Windows protected your PC", click "More info" and then "Run anyway". If pinning from the app does not work (on Windows 10 or an older build of Windows 11), right-click `TaskBarLauncher.exe` and choose "Pin to taskbar".

To update the portable version, right-click an empty part of the window, choose "Quit TaskBarLauncher", and copy the new folder over the old one. Your apps are kept in `%LOCALAPPDATA%\Keyaki Software\TaskBarLauncher`. To uninstall, unpin and quit the app, then delete the folder, the data folder, and `TaskBarLauncher` in `%APPDATA%\Microsoft\Windows\Start Menu\Programs` if it is there.

### How to use

- **Add apps**: click "+" and choose files, or press the pencil button and drag icons onto the window. You can add apps, shortcuts, documents and other files, and drag folders onto the window.
- **Search**: just start typing after the window opens. Press Enter to open the first match, or Esc to clear.
- **Filter by file type**: click the funnel button next to the search box, or type an extension such as ".pdf".
- **Reorder**: drag an icon.
- **Remove**: press the pencil button and click "×". The app itself is not deleted.
- **Remove all**: press the pencil button, then the trash button. While you are searching or filtering, only the items shown are removed. You can undo until the window closes.
- **Settings**: press the gear button to change the theme, icon size and sort order (manual, by name, most used).
- **Rename**: right-click an icon.
- **Close**: click outside, press Esc or click the "×" at the top right. While you are editing, or before you add anything, clicking outside does not close the window, so that you can drag icons onto it.

| Drag to add | Reorder and remove |
|---|---|
| ![Drag apps or shortcuts onto the window to add them](docs/images/en-add.png) | ![Drag to reorder and press × to remove](docs/images/en-edit.png) |

### Requirements

Windows 10 (version 2004 or later) or Windows 11, 64-bit. Nothing else to install.

### Support and license

Bug reports and feature requests: [Issues](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/issues). If you would like to support development, visit [Ko-fi](https://ko-fi.com/keyaki_software).

TaskBarLauncher is free to use. Your data stays on your PC, and there are no ads. You may not decompile, disassemble or otherwise reverse engineer this software, except to the extent expressly permitted by applicable law. This software is provided "as is", and Keyaki Software is not liable for any damages arising from its use. Licenses for the open source software used are in `TaskBarLauncher\THIRD_PARTY_LICENSES.txt`.
