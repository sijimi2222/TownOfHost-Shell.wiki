# TOH-Shell Launcherの使い方

TOH-Shell Launcherは、TOH-Shellの起動・状態確認・アップデート・β版管理などをまとめて行えるWindows向けランチャーです。

---

## ダウンロード

GitHubの **TOH-Shell Launcher のRelease** から、

`TOH-Shell-Launcher-v0.1.0.zip`

をダウンロードしてください。

> GitHubが自動で表示する「Source code (zip)」「Source code (tar.gz)」はランチャー本体ではありません。  
> `TOH-Shell-Launcher-v0.1.0.zip` をダウンロードしてください。

---

## 起動方法

1. ダウンロードした `TOH-Shell-Launcher-v0.1.0.zip` を展開します。
2. 展開したフォルダを開きます。
3. `TOH-Shell.Launcher.exe` を起動します。

同じフォルダに入っているDLLファイルは削除しないでください。

### Windowsから警告が表示された場合

TOH-Shell Launcherは現在コード署名を行っていないため、Windowsから警告が表示される場合があります。

必ず **TOH-Shell公式GitHubのReleaseからダウンロードしたもの** を使用してください。

---

# ホーム

ホームでは、現在のTOH-ShellやAmong Usの状態を確認できます。

表示される主な情報：

- 現在インストールされているTOH-Shellのバージョン
- 現在公開されている最新バージョン
- Among Usの検出状態
- BepInExの導入状態
- TOH-Shellの導入状態

---

## Among Usを起動

中央の

`Among Usを起動`

を押すと、検出されているAmong Usを起動できます。

---

## Steamで起動

`Steamで起動`

を押すとSteam版Among Usを起動できます。

---

## Epic Gamesで起動

`Epic Gamesで起動`

を押すとEpic Games版Among Usの起動を試みます。

Epic Games版Among Usが見つからない場合は、Epic Games Launcherのライブラリを開きます。

> Epic Games版の直接起動機能は現在未検証です。

---

## Among Usフォルダを選択

Among Usを自動で見つけられない場合は、

`Among Usフォルダを選択`

からAmong Usがインストールされているフォルダを指定してください。

一度選択した場所はランチャーに保存されます。

---

## ゲームフォルダを開く

`ゲームフォルダを開く`

を押すと、現在設定されているAmong Usフォルダをエクスプローラーで開きます。

---

## MODフォルダを開く

`MODフォルダを開く`

を押すと、

`Among Us\BepInEx\plugins`

を開きます。

---

## 再スキャン

`再スキャン`

を押すと、Among Us・BepInEx・TOH-Shellの状態をもう一度確認します。

MODを入れ替えたあとなどに使用できます。

---

# DLLを更新

ホームの

`DLLを更新`

を押すと、GitHubで現在公開されている最新版を確認します。

すでに最新版の場合は、

`現在すでに公開最新版です`

と表示されます。

新しいバージョンがある場合は確認画面が表示され、更新を実行できます。

更新時は以下の処理が自動で行われます。

1. GitHubから公開最新版を取得
2. 配布ZIPをダウンロード
3. `TownOfHost-Shell.dll` を取り出す
4. 現在使用中のDLLをバックアップ
5. 最新版DLLへ更新
6. TOH-Shellの状態を再確認

Among Usが起動中の場合は更新できません。

> 新しい公開バージョンが存在する状態での自動更新は、現在最終テスト前です。

---

# MOD管理

左側メニューの

`MOD管理`

からTOH-Shellの管理ができます。

---

## β版をインストール

β版が公開されている場合、

`β版をインストール`

が表示されます。

β版をインストールすると、現在使用している公開版DLLは自動でバックアップされます。

β版は正式公開前のバージョンのため、不具合やエラーが発生する場合があります。

---

## 公開最新版に戻す

β版を使用中の場合、

`公開最新版に戻す`

が表示されます。

押すとGitHubから現在の公開最新版を取得し、β版から公開版へ戻します。

戻す前のDLLも自動でバックアップされます。

---

# バックアップ

DLLを変更する前に、ランチャーが現在のDLLを自動でバックアップします。

バックアップは通常、

`%LocalAppData%\TOH-Shell Launcher\Backups`

に保存されます。

---

# 対応環境

現在のLauncherは以下を対象としています。

**Windows 64bit**

対応予定・対応中：

- Steam版 Among Us
- Epic Games版 Among Us
- TOH-Shell
- TOH-Shell β版

---

# よくある問題

## Among Usが見つからない

`Among Usフォルダを選択`

から手動でAmong Usフォルダを指定してください。

---

## DLLを更新できない

Among Usが起動していないか確認してください。

Among Us起動中は、安全のためDLLを変更できません。

---

## Epic Games版が起動しない

Epic Games版の直接起動機能は現在未検証です。

Epic Games Launcherが開いた場合は、ライブラリからAmong Usを起動してください。

---

## β版で不具合が発生した

MOD管理から

`公開最新版に戻す`

を使用してください。

---

# 現在のLauncherバージョン

**TOH-Shell Launcher v0.1.0**

初回公開版のため、今後機能追加やUI改善を予定しています。