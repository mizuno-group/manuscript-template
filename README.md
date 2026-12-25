# manuscript-template

研究室で英文の原著論文を書くときのテンプレートです。生命科学系も情報系も同じファイルを使います。本文は `main.tex` に書き，引用する文献は `paperpile.bib` に，図は `materials/` に入れてください。

初めて使う方はひとまず見本の PDF を出してみてください。著者名やタイトルはその後で変えれば大丈夫です。

- [Windows で書く場合](#wsl)は WSL 上の Ubuntu で PDF を作ります。エディタは普段使っているもので構いません。
- [Overleaf で書く場合](#overleaf)はブラウザだけで始められます。共同で原稿に手を入れる際に便利です。

どちらで書く場合も[論文の構成](#writing)と[文献の入れ方](#references)は共通です。共同執筆の際は GitHub と Overleaf のどちらにある原稿を更新するかを最初に決めておいてください。

<a id="wsl"></a>
## Windows で書く

### 1. Ubuntu を使えるようにする

すでに WSL で Ubuntu を使っていれば次に進んでください。初めての方は Windows のスタートメニューから PowerShell を管理者として開き，以下を実行します。

```powershell
wsl --install -d Ubuntu
```

再起動を求められたら Windows を再起動します。スタートメニューから Ubuntu を開き，初回にユーザー名とパスワードを設定してください。パスワードは入力しても画面には表示されません。

**ここから先のコマンドは Ubuntu で実行します。**  TeX のインストールは多少時間がかかりますが，最初の一度で済みます。

```bash
sudo apt update
sudo apt install git gh nano latexmk texlive-latex-extra texlive-fonts-recommended lmodern
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
```

GitHub には原稿を読み書きするアカウントでログインします。すでに GitHub との間で原稿をやり取りできている方は最後の 2 行を省いて構いません。

### 2. 論文ごとにリポジトリを作る

**研究室のテンプレートは公開しています。原稿は論文ごとに Private のリポジトリを作って，そちらに置いてください。** 共著者がすでに作っていれば，同じものを使います。

[研究室のテンプレート](https://github.com/mizuno-group/manuscript-template)を開き，**Use this template → Create a new repository** を選びます。保存先と論文用の名前を指定し，**Private** を選んで作成します。研究室で引き継ぐ原稿は，できるだけ `mizuno-group` に置いてください。

手元に clone するのは，今作った論文用のリポジトリです。これで `git push` の送り先（`origin`）も論文用になるので，自分で設定し直す必要はありません。

以下の `OWNER` と `PAPER` を作成したリポジトリの URL にある所有者名とリポジトリ名に置き換えます。例えば URL が `https://github.com/example/paper-liver` なら `OWNER/PAPER` は `example/paper-liver` です。

```bash
mkdir -p ~/papers
cd ~/papers
gh repo clone OWNER/PAPER
cd PAPER
git remote -v
latexmk -pdf main.tex
explorer.exe .
```

`git remote -v` に論文用の URL が出ていることと，GitHub 上で論文名の横に **Private** と表示されることを確認してください。送り先が `mizuno-group/manuscript-template` の場合は，そのまま push しないでください。論文用のリポジトリを別のフォルダに clone し，手を入れた原稿や図だけをそちらにコピーします。

開いたフォルダにある `main.pdf` を見てください。本文の後に図表と補足資料があり，本文中の図番号をクリックして図に移れれば準備完了です。

### 3. 書いたところを PDF で見る

例えば Ubuntu で `nano main.tex` を実行してタイトルを変えてみてください。Ctrl + O，Enter で保存し，Ctrl + X で終了します。もう一度 `latexmk -pdf main.tex` を実行すると PDF が更新されます。引用や図表の番号をそろえるために必要な処理も latexmk が行います。

原稿を保存するたびに PDF を作り直したい場合は，別のターミナルで同じフォルダに移動し，以下を実行しておくと便利です。Ctrl + C で終了します。

```bash
latexmk -pdf -pvc -view=none main.tex
```

<a id="overleaf"></a>
## Overleaf で書く

1. GitHub の **Code → Download ZIP** でテンプレートを取得します。配布用の ZIP を受け取っていればそちらを使ってください。
2. Overleaf で **New project → Existing project (.zip)** を選び，ZIP を読み込みます。
3. `main.tex` を開き，**Recompile** を押します。設定は **Main document** が `main.tex`，**Compiler** が `pdfLaTeX` です。

GitHub の ZIP で全ファイルが一つのフォルダに入った場合は，その中身を一階層上に移してください。`main.tex` と `manuscript.sty` がプロジェクト直下に並び，`materials/` の中に図があれば WSL と同じ原稿が使えます。

WSL で執筆中の原稿を Overleaf に移すときは変更をコミットしてから次のコマンドで ZIP を作れます。ひとつ上のフォルダにできる `manuscript.zip` には，直近のコミットに含まれる原稿と図が入ります。

```bash
git archive --format=zip --output=../manuscript.zip HEAD main.tex manuscript.sty paperpile.bib materials
```

<a id="writing"></a>
## 論文を書く

`main.tex` の冒頭で `life` と `info` を切り替えます。例えば情報系であれば `\usepackage[info]{manuscript}` としてください。

| 設定 | 本文の順序 |
| --- | --- |
| `life` | Introduction → Results → Discussion → Methods |
| `info` | Introduction → Materials and methods → Results and discussion → Conclusion |

見本を一通り見たら，`\examplestrue` を **`\examplesfalse`** に変えます。これで説明文と見本の図表が消えます。`\example{...}` の下の空行に自分の文章を書いてください。所属は東大薬学と統数研を入れてあります。著者名，所属番号，および連絡先は実際の著者に合わせてください。

何から書くか迷うようであれば，先に図を並べて，各図から何が言えるかを一文ずつ書いてみてください。その一文を順に読んだときに研究の出発点となった問いに答えられているでしょうか。途中で話が飛ぶようであれば，説明が足りないのか，比較すべきデータが足りないのかを考えます。ここまで整理できると，Results はかなり書きやすくなると思います。

- **結果と考察**　例えば「精度が上がった」と書く際は何を予測し，何と比べてどれだけ上がったのかを示します。なぜ上がったと考えるかは結果と区別して書いてください。`info` では対応する結果の直後に考察を置き，最後の節に結論をまとめます。
- **方法**　`\begin{methods}` と `\end{methods}` の間に一度だけ書きます。出力位置は設定に応じて変わります。`\printmethods` は残してください。
- **図表**　例えば `materials/figure1.pdf` を用意し，巻末の `\begin{figure}` から `\end{figure}` までの各行の先頭の `%` を外します。本文で `Fig.~\ref{fig:main}` と書くと図番号が入ります。図を増やす際は `\label{...}` の名前も変えます。表の例も同じ箇所にあります。
- **補足資料**　末尾の `\startsupplement` の後に書きます。図，表，および式はそれぞれ S1 から始まります。補足がなければ冒頭の `\withsifalse` の前の `%` を外してください。

<a id="references"></a>
## Paperpile から文献を入れる

文献を追加する際には文献の書誌情報を登録する作業と，本文のどこで引用するかを示す作業があります。前者を `paperpile.bib` に，後者を `main.tex` に書きます。

### まず 1 報引用する

1. Paperpile で文献を選び，**Ctrl + B** で BibTeX をコピーします。`paperpile.bib` の末尾に貼り付けてください。すでに登録した文献ならこの作業は不要です。
2. 同じ文献を選んだ状態で **Ctrl + K** を押し，引用キーをコピーします。本文の引用箇所に `\citep{引用キー}` と書き，波括弧の中をコピーしたキーに置き換えます。Mac では Ctrl の代わりに Command を使います。
3. PDF を作り直し，本文に番号が入り，References に意図した文献が出ていることを確認します。

試しに見本の文献を使う場合は，`\examplesfalse` にして Introduction に次の一文を入れてください。書誌情報は登録してあります。

```tex
Wilkinson and colleagues proposed the FAIR principles for research data~\citep{wilkinson2016fair}.
```

著者全員で同じ `paperpile.bib` を使えば，同じ論文を別々のキーで登録せずに済みます。見本の 2 報は引用しなければ文献一覧には出ません。

### 文献をまとめて更新したい場合

論文ごとに Paperpile のフォルダを一つ作り，その中の文献をまとめて BibTeX で書き出す方法もあります。ファイル全体を置き換える際は共著者が追加した文献が抜けていないかを確認してください。

自動更新を使う場合は担当者を一人決め，書誌情報を Paperpile 側で直します。同期先のファイルを直接編集しても次の更新で上書きされます。

- **GitHub**　Paperpile の **Workflows and Integrations → BibTeX Export** で論文用フォルダを選び，出力先に論文のリポジトリ，ブランチ，および `paperpile.bib` を指定します。共有フォルダは自動出力の対象外です。Paperpile Bot を共同編集者として招待する必要があるので，利用する場合は事前にリポジトリの管理者に相談してください。更新後は `git pull --ff-only` で手元に反映します。
- **Overleaf**　Paperpile の **Workflows and Integrations → Overleaf Integration** で論文用フォルダのリンクを取得します。見本の `paperpile.bib` を別名に変えてから，**New File → From External URL** でリンク先を `paperpile.bib` として追加します。変更が反映されない場合はリンクしたファイルを更新してください。リンクを知っている人は文献一覧を取得できるため，原稿や Git には書き込みません。

## 原稿を共有する

GitHub を使う場合は，作業を始める前に `git pull --ff-only` で共著者の変更を取り込みます。作業が一区切りついたら，以下のように変更内容を確認してから共有します。

```bash
git status
git diff
git add main.tex paperpile.bib
# 図を追加した場合はそのファイルも指定します。例　git add materials/figure1.pdf
git diff --cached
git commit -m "Describe the primary comparison in Results"
git push
```

初回のコミットで名前とメールアドレスを求められた場合は，このフォルダで `git config user.name "自分の名前"` と `git config user.email "自分のメールアドレス"` を実行してください。GitHub にログインする操作と，変更を記録する人の名前を設定する操作は別です。

原稿を見てもらう際は冒頭の `\reviewtrue` の前の `%` を外すと行番号が付きます。`\blindtrue` は PDF 上の著者欄と謝辞等を隠します。匿名査読に出す際は本文やリンクに残る名前と，提出するソースや図の情報も確認してください。

Overleaf で執筆していた場合も，投稿時には PDF とソース一式を同じ版で残しておいてください。査読後にどこをどう変えたかをたどる際に役立ちます。

### Codex で推敲する場合

執筆の際に注意してほしいことを [AGENTS.md](AGENTS.md) にまとめてあります。どの箇所を何のために読んでほしいかを伝えると，具体的な指摘が得られます。

> Figure 2 と Results の対応を見てください。比較の相手や分母が読み取れない箇所と，図から言える範囲を越えている記述を挙げてください。今回は指摘だけで構いません。原稿はまだ変更しないでください。

## うまくいかないとき

| 症状 | どこを見るか |
| --- | --- |
| PDF ができない | ログの最初のエラーを見ます。図のファイル名と大文字・小文字，および `{` と `}` の対応を確認してください。 |
| 引用が `?` になる | `\citep{...}` の中身と `paperpile.bib` の `@article{` 等の直後にあるキーを照合します。 |
| 図番号が `??` になる | `\label` が `\caption` の後にあるか，本文の `\ref` と名前が一致しているかを確認します。 |
| 見本が消えない | `main.tex` の冒頭が `\examplesfalse` になっているか，正しいプロジェクトを開いているかを確認します。 |

### 公式の手順

[WSL のインストール](https://learn.microsoft.com/ja-jp/windows/wsl/install) · [GitHub テンプレート](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) · [Overleaf へのアップロード](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project) · [Paperpile の引用操作](https://help.paperpile.com/h/copy-paste-latex-commands/) · [BibTeX の同期](https://paperpile.com/h/sync-bibtex-files/) · [Overleaf との連携](https://paperpile.com/h/overleaf/)
