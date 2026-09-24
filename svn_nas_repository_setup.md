# NASフォルダにSVNリモートリポジトリを作成する手順（除外設定付き）

NASの共有フォルダにリポジトリを置き、`file://` プロトコルでアクセスする方法です。
Windowsのコマンドライン（TortoiseSVN付属のCLIでも可）を前提にしています。

---

## 前提

- NASの共有フォルダ（例: `\\NAS\share\svn`）にアクセスできること
- SVNクライアント（コマンドライン版）がインストールされていること
  - TortoiseSVNの場合、インストール時に「command line client tools」を有効にしてください

---

## 手順

### 1. NASにリポジトリを作成

```bat
svnadmin create "\\NAS\share\svn\myrepo"
```

TortoiseSVNを使う場合は、NAS上の空フォルダを右クリックして
「TortoiseSVN → ここにリポジトリを作成」でも作成できます。

### 2. 標準ディレクトリ構成（trunk / branches / tags）を作成

```bat
svn mkdir file://NAS/share/svn/myrepo/trunk file://NAS/share/svn/myrepo/branches file://NAS/share/svn/myrepo/tags -m "初期構成"
```

> **補足:** ドライブ割り当て（例: `Z:`）をしている場合、URLは次のようになります。
> `file:///Z:/svn/myrepo/trunk`

### 3. 既存のローカルフォルダをそのまま作業コピーにする

```bat
cd C:\work\myproject
svn checkout file://NAS/share/svn/myrepo/trunk .
```

trunkは空なので、既存ファイルは未管理のまま残ります。
`svn import` よりもこちらのほうが、除外設定を先に入れられるのでおすすめです。

### 4. 除外設定を作成

プロジェクト直下に `ignore.txt` を作り、除外パターンを1行ずつ書きます。

```text
bin
obj
*.log
*.tmp
.vs
node_modules
Thumbs.db
```

これをプロパティとして設定します。

```bat
svn propset svn:global-ignores -F ignore.txt .
```

| プロパティ | 対象範囲 | 備考 |
|---|---|---|
| `svn:global-ignores` | 設定したフォルダ＋全サブフォルダ | SVN 1.8以降 |
| `svn:ignore` | 設定したフォルダの直下のみ | 旧来の方式 |

### 5. ファイルを追加してコミット

```bat
svn add --force .
svn status
svn commit -m "初回コミット"
```

コミットの前に `svn status` で、除外したいファイルが `A`（追加予定）になっていないか確認してください。

---

## 補足

### 除外設定の管理

`ignore.txt` 自体もコミットしておくと、あとで除外設定を変更するときに便利です。
変更したら、もう一度 `propset` を実行してコミットします。

```bat
svn propset svn:global-ignores -F ignore.txt .
svn commit -m "除外設定を更新"
```

### PC全体で常に除外したい場合

`%APPDATA%\Subversion\config` の `global-ignores` に記述する方法もあります。

```ini
[miscellany]
global-ignores = *.o *.lo *.la Thumbs.db desktop.ini
```

ただし、この設定は自分のPCにしか効きません。チームで共有したい除外設定はプロパティで管理してください。

### 複数人で使う場合の注意

`file://` 方式は、1人か少人数での利用なら問題ありません。
複数人で同時に使う場合は、NAS側でsvnserveやApacheを動かし、`svn://` や `http://` でアクセスするほうが安全です。
Synologyなど、NASによっては専用パッケージが用意されている場合があります。

### Mac / Linuxの場合

NASをマウントしたパスに置き換えれば、同じ手順で作成できます。

```bash
svnadmin create /Volumes/share/svn/myrepo
svn mkdir file:///Volumes/share/svn/myrepo/trunk file:///Volumes/share/svn/myrepo/branches file:///Volumes/share/svn/myrepo/tags -m "初期構成"
```
