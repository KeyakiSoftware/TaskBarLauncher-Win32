# TaskBarLauncher：タスクバーから 1 クリックでアプリを開く Windows 用ランチャー

TaskBarLauncher は、タスクバーに固定したアイコンから、よく使うアプリをすぐに開ける無料のランチャーです。
アイコンを押すと、スマホのフォルダーのような小ウィンドウがタスクバーの上にふわっと開きます。アプリを選ぶと起動し、小ウィンドウは自動で閉じます。

開発: Keyaki Software　／　バージョン: 1.0.0　／　対応 OS: Windows 10 / 11

[English](#english)

![TaskBarLauncher：タスクバーのアイコンを押すと、登録したアプリが小ウィンドウに並んで開く](docs/images/ja-launch.png)

## 入手方法（インストール不要）

1. [ここから ZIP をダウンロード](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/archive/refs/heads/main.zip)します（このページ右上の「Code」→「Download ZIP」と同じものです）。
2. ZIP を右クリック →「プロパティ」→ 下の「許可する」にチェックを入れて「OK」を押します（起動時の警告を減らせます）。
3. ZIP を展開し、中の **`TaskBarLauncher` フォルダー**を、ずっと置いておく場所に移します（タスクバーに固定したあとで移動すると、開けなくなります）。
4. `TaskBarLauncher` フォルダーの `TaskBarLauncher.exe` を起動し、小ウィンドウの「固定する」を押して、Windows の確認画面で許可します。

- `TaskBarLauncher.exe` は同じフォルダーのファイルを使って動きます。**exe だけを取り出さず、フォルダーごと**置いてください。
- 初めて起動したときに「Windows によって PC が保護されました」と表示された場合は、「詳細情報」→「実行」を押してください。
- 「固定する」で固定できない場合（Windows 10 や、更新していない Windows 11 など）は、`TaskBarLauncher.exe` を右クリックして「タスクバーにピン留めする」を選んでください。見当たらないときは「その他のオプションを確認」の中にあります。

### 更新

自動では更新されません。小ウィンドウの空いている所を右クリック →「TaskBarLauncher を終了」で終了してから、新しいバージョンを同じ手順でダウンロードし、`TaskBarLauncher` フォルダーを同じ場所で入れ替えてください。登録したアプリは別の場所に保存されているので、そのまま引き継がれます。

### アンインストール

1. タスクバーのアイコンを右クリックして、ピン留めを外します。
2. 小ウィンドウの空いている所を右クリック →「TaskBarLauncher を終了」で終了し、`TaskBarLauncher` フォルダーを削除します。
3. スタートメニューに TaskBarLauncher が残っている場合は、`%APPDATA%\Microsoft\Windows\Start Menu\Programs` の `TaskBarLauncher` を削除します。
4. 登録内容も消す場合は、`%LOCALAPPDATA%\Keyaki Software\TaskBarLauncher` フォルダーを削除します。

## 使い方

| したいこと | 操作 |
|---|---|
| 開く・閉じる | タスクバーのアイコンを押す。閉じるのは、外側のクリックや Esc でもできます |
| アプリを登録する | 「＋」でファイルを選ぶ。または、鉛筆ボタンを押してから、デスクトップなどのアイコンをドラッグする |
| 並べ替える | アイコンをつかんで動かす |
| 登録を外す | 鉛筆ボタンを押して「×」。または右クリック →「登録を外す」（アプリ自体は消えません） |
| 名前を変える | 右クリック →「名前を変更」 |
| 終了する | 小ウィンドウの空いている所を右クリック →「TaskBarLauncher を終了」 |

| ドラッグで登録 | 並べ替えと整理 |
|---|---|
| ![アプリやショートカットを小ウィンドウにドラッグして登録](docs/images/ja-add.png) | ![ドラッグで並べ替え、「×」で登録を外す](docs/images/ja-edit.png) |

- 登録できるのは、アプリ（`.exe`）とショートカット（`.lnk`、`.url`）です。ゲームのショートカットも登録できます。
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

開発を応援していただける場合は、[Ko-fi](https://ko-fi.com/keyaki_software) からご支援いただけます（小ウィンドウの空いている所を右クリック →「開発を支援（Ko-fi）」からも開けます）。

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

### Download (no installation required)

1. [Download the ZIP](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/archive/refs/heads/main.zip).
2. Right-click the ZIP, choose Properties, check "Unblock" and click OK.
3. Extract it and move the whole `TaskBarLauncher` folder to where you want to keep it. If you move it after pinning, the pinned icon stops working.
4. Run `TaskBarLauncher.exe` in that folder, press the pin button in the window and allow it when Windows asks.

If Windows shows "Windows protected your PC", click "More info" and then "Run anyway". If pinning from the app does not work (on Windows 10 or an older build of Windows 11), right-click `TaskBarLauncher.exe` and choose "Pin to taskbar".

To update, right-click an empty part of the window, choose "Quit TaskBarLauncher", and replace the folder in the same place. Your apps are kept in `%LOCALAPPDATA%\Keyaki Software\TaskBarLauncher`. To uninstall, unpin and quit the app, then delete the folder, the data folder, and `TaskBarLauncher` in `%APPDATA%\Microsoft\Windows\Start Menu\Programs` if it is there.

### How to use

- **Add apps**: click "+" and choose files, or press the pencil button and drag icons onto the window. Apps (`.exe`) and shortcuts (`.lnk`, `.url`) are supported.
- **Reorder**: drag an icon.
- **Remove**: press the pencil button and click "×". The app itself is not deleted.
- **Rename**: right-click an icon.

| Drag to add | Reorder and remove |
|---|---|
| ![Drag apps or shortcuts onto the window to add them](docs/images/en-add.png) | ![Drag to reorder and press × to remove](docs/images/en-edit.png) |

### Requirements

Windows 10 (version 2004 or later) or Windows 11, 64-bit. Nothing else to install.

### Support and license

Bug reports and feature requests: [Issues](https://github.com/KeyakiSoftware/TaskBarLauncher-Win32/issues). If you would like to support development, visit [Ko-fi](https://ko-fi.com/keyaki_software).

TaskBarLauncher is free to use. Your data stays on your PC, and there are no ads. You may not decompile, disassemble or otherwise reverse engineer this software, except to the extent expressly permitted by applicable law. This software is provided "as is", and Keyaki Software is not liable for any damages arising from its use. Licenses for the open source software used are in `TaskBarLauncher\THIRD_PARTY_LICENSES.txt`.
