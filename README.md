# manuscript-template

研究室で英文の原著論文を書くときのテンプレートです。生命科学系も情報系も同じファイルを使います。本文は `main.tex` に書き，引用する文献は `paperpile.bib` に，図は `materials/` に入れてください。

Windows では **WSL + VS Code + LaTeX Workshop** を使います。まずは見本のタイトルを変えて保存し，隣に開いた PDF にも反映されることを確認してみてください。

[初回の準備](#setup) · [原稿を開く](#open) · [論文を書く](#writing) · [文献を入れる](#references) · [共著者と共有する](#share) · [Overleaf で書く](#overleaf) · [困ったとき](#help)

<a id="setup"></a>
## 初回の準備

### 1. Windows に VS Code と WSL を入れる

1. [VS Code](https://code.visualstudio.com/download) の Windows 版をインストールします。途中で **Add to PATH** にチェックを入れてください。
2. VS Code で **Ctrl + Shift + X** を押して拡張機能を開き，[WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl)（Microsoft）をインストールします。
3. Windows のスタートメニューから PowerShell を管理者として開き，以下を実行します。すでに WSL で Ubuntu を使っている方はこの手順を省いてください。

```powershell
wsl --install -d Ubuntu
```

再起動を求められたら Windows を再起動します。スタートメニューから Ubuntu を開き，初回にユーザー名とパスワードを設定してください。入力中のパスワードは画面に表示されません。

### 2. Ubuntu に TeX と Git を入れる

**ここから先のコマンドは Ubuntu で実行します。** PDF は Ubuntu 側で作るので，Windows 側に TeX を入れる必要はありません。

```bash
sudo apt update
sudo apt install git gh latexmk texlive-latex-extra texlive-fonts-recommended lmodern
```

論文用のリポジトリにアクセスできる GitHub アカウントでログインします。表示された案内に沿ってブラウザで認証してください。すでに Ubuntu から GitHub とやり取りできていれば，次の 2 行は省いて構いません。

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
```

### 3. 論文用のリポジトリを手元に置く

**テンプレートは公開しています。原稿は論文ごとに Private のリポジトリを作り，そちらに置いてください。** 共著者から論文用の URL をもらっていれば，そのまま次のコマンドに進みます。

自分で作る場合は GitHub にログインし，[研究室のテンプレート](https://github.com/mizuno-group/manuscript-template)から **Use this template → Create a new repository** を選びます。保存先は原則 `mizuno-group` とし，論文用の名前を付けて **Private** で作成します。作成できない場合は研究室の管理者に相談してください。

例えば論文用の URL が `https://github.com/mizuno-group/paper-liver` なら以下のようにします。以降の `mizuno-group/paper-liver` と `paper-liver` は自分の論文に合わせて読み替えてください。

```bash
mkdir -p ~/papers
cd ~/papers
gh repo clone mizuno-group/paper-liver
cd paper-liver
git remote -v
code .
```

`git remote -v` に論文用の URL が出ていることと，GitHub 上の **Private** の表示を確認してください。送り先を自分で設定し直す必要はありません。

### 4. VS Code で見本の PDF を開く

1. フォルダを信頼するか聞かれたら，自分で作成した原稿か，出所と中身を確認した原稿に限って信頼します。VS Code の左下に **WSL: Ubuntu** と表示され，左のファイル一覧に `main.tex` があれば先に進みます。
2. このウィンドウで **Ctrl + Shift + X** を押し，[LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)（James Yu）を **WSL 側** にインストールします。**Install in WSL: Ubuntu** と出たら，そちらを選んでください。
3. **Ctrl + Shift + E** でファイル一覧に戻り，`main.tex` を開きます。**Ctrl + Alt + B** で PDF を作り，処理が終わったら **Ctrl + Alt + V** で開きます。
4. `main.tex` の `A concise title stating the main finding` を好きな英語のタイトルに変え，**Ctrl + S** を押します。PDF の 1 ページ目に新しいタイトルが出れば準備完了です。

共著者がすでに書き始めている場合は PDF を開くところまでで十分です。

<a id="open"></a>
## 次回からの開き方

Ubuntu を開き，以下を実行します。`git pull --ff-only` で共著者の変更を取り込んでから原稿を開きます。

```bash
cd ~/papers/paper-liver
git pull --ff-only
code .
```

`code .` の最後のピリオドは「今いるフォルダ」を指します。フォルダごと開くと，この論文の[設定](.vscode/settings.json)が読み込まれます。長い英文は画面の幅に合わせて折り返され，`main.tex` を保存するたびに `latexmk` が引用や図表の番号をそろえて PDF を更新します。

| やりたいこと | 操作 |
| --- | --- |
| 原稿の横に PDF を開く | `main.tex` で **Ctrl + Alt + V** |
| 書いている箇所を PDF で見る | 本文にカーソルを置いて **Ctrl + Alt + J** |
| PDF から本文に戻る | PDF の該当箇所を **Ctrl + クリック** |
| 文献や図だけを差し替えた後に PDF を作り直す | `main.tex` で **Ctrl + Alt + B** |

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
- **補足資料**　末尾の `\startsupplement` の後に書きます。図，表，および式はそれぞれ S1 から始まります。補足がなければ冒頭の `\withsifalse` の前の `%` を外してください。

### 図を入れる

グラフや模式図は **PDF**（ベクター形式）で書き出すと，拡大しても線や文字が鮮明です。顕微鏡画像やヒートマップには **PNG** が便利です。写真は **JPEG** のままでも使えます。

例えば `materials/figure1.pdf` を用意し，`main.tex` の巻末にある `\begin{figure}` から `\end{figure}` までの各行の先頭の `%` を外します。図を読み込む行では拡張子を省いています。

```tex
\includegraphics[width=.95\linewidth]{materials/figure1}
```

本文で `Fig.~\ref{fig:main}` と書くと図番号が入ります。図を増やす際は `\label{...}` の名前も変えてください。表の例も巻末にあります。

**図の差し替え**　例えば `figure1.pdf` を `figure1.png` に差し替える場合は，古い PDF を `materials/` から外します。原稿に古い図が残る場合は，Ubuntu の論文フォルダで `latexmk -g -pdf main.tex` を実行してください。

**SVG の変換**　SVG は編集用に残し，原稿には PDF を使います。初回は Ubuntu で `sudo apt install inkscape` を実行してください。論文フォルダで以下を実行すると PDF ができます。SVG を修正した際も同じコマンドで更新できます。

```bash
inkscape materials/figure1.svg --export-filename=materials/figure1.pdf
```

<a id="references"></a>
## Paperpile から文献を入れる

書誌情報は `paperpile.bib` にまとめ，本文には引用キーだけを書きます。

### まず 1 報引用する

1. Paperpile で文献を選び，**Ctrl + B** で BibTeX をコピーします。`paperpile.bib` の末尾に貼り付けて保存してください。すでに登録した文献ならこの作業は不要です。
2. `main.tex` の引用箇所に `\citep{}` と書きます。Paperpile で同じ文献を選び，**Ctrl + K** で引用キーをコピーして波括弧の中に貼り付けてください。VS Code で `\citep{` と打った際に候補が出れば，そこから選んでも構いません。
3. `main.tex` を保存し，本文に番号が入り，References に意図した文献が出ていることを確認します。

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

<a id="share"></a>
## 原稿を共有する

**Ctrl + S で保存した段階では，変更は手元にしかありません。** 作業が一区切りついたら，VS Code の「ターミナル」から「新しいターミナル」を開き，変更内容を確認してから GitHub に送ります。以下は本文と文献を更新した場合の例です。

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

投稿時には PDF とソース一式を同じ版で残しておいてください。査読後にどこをどう変えたかをたどる際に役立ちます。

### Codex で推敲する場合

執筆の際に注意してほしいことを [AGENTS.md](AGENTS.md) にまとめてあります。どの箇所を何のために読んでほしいかを伝えると，具体的な指摘が得られます。

> Figure 2 と Results の対応を見てください。比較の相手や分母が読み取れない箇所と，図から言える範囲を越えている記述を挙げてください。今回は指摘だけで構いません。原稿はまだ変更しないでください。

<a id="overleaf"></a>
## Overleaf で書く

共同で原稿に手を入れる際は，GitHub と Overleaf のどちらにある原稿を更新するかを最初に決めてください。Overleaf だけで書く場合は WSL や VS Code の準備は不要です。

1. GitHub の **Code → Download ZIP** でテンプレートを取得します。配布用の ZIP を受け取っていればそちらを使ってください。
2. Overleaf で **New project → Existing project (.zip)** を選び，ZIP を読み込みます。
3. `main.tex` を開き，**Recompile** を押します。設定は **Main document** が `main.tex`，**Compiler** が `pdfLaTeX` です。

GitHub の ZIP で全ファイルが一つのフォルダに入った場合は，その中身を一階層上に移してください。`main.tex` と `manuscript.sty` がプロジェクト直下に並び，`materials/` の中に図があれば WSL と同じ原稿が使えます。

WSL で執筆中の原稿を Overleaf に移すときは変更をコミットしてから次のコマンドで ZIP を作れます。ひとつ上のフォルダにできる `manuscript.zip` には，直近のコミットに含まれる原稿と図が入ります。

```bash
git archive --format=zip --output=../manuscript.zip HEAD main.tex manuscript.sty paperpile.bib materials
```

<a id="help"></a>
## うまくいかないとき

| 症状 | どこを見るか |
| --- | --- |
| `code .` が使えない | Windows 版 VS Code のインストール時に **Add to PATH** を選んだか確認し，Ubuntu を開き直します。 |
| 左下に WSL の表示がない | Windows 側で WSL 拡張機能を確認し，Ubuntu の論文フォルダから `code .` で開き直します。 |
| 保存しても PDF が変わらない | WSL 側に LaTeX Workshop が入っているか確認し，`main.tex` で **Ctrl + Alt + B** を押します。 |
| PDF ができない | Ubuntu の論文フォルダで `latexmk -pdf -halt-on-error main.tex` を実行し，最初のエラーを確認します。`latexmk` が見つからなければ[初回の準備](#setup)の手順 2 に戻ります。 |
| `git remote -v` に `mizuno-group/manuscript-template` が出る | そのまま push せず，論文用のリポジトリを別のフォルダに clone し，編集した原稿や図だけをそちらにコピーします。 |
| 引用が `?` になる | `\citep{...}` の中身と `paperpile.bib` の `@article{` 等の直後にあるキーを照合します。 |
| 図番号が `??` になる | `\label` が `\caption` の後にあるか，本文の `\ref` と名前が一致しているかを確認します。 |
| 見本が消えない | `main.tex` の冒頭が `\examplesfalse` になっているか，正しいプロジェクトを開いているかを確認します。 |

### 公式の手順

[WSL のインストール](https://learn.microsoft.com/ja-jp/windows/wsl/install) · [VS Code と WSL](https://code.visualstudio.com/docs/remote/wsl) · [LaTeX Workshop](https://github.com/James-Yu/LaTeX-Workshop/wiki) · [GitHub テンプレート](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) · [Overleaf へのアップロード](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project) · [Paperpile の引用操作](https://help.paperpile.com/h/copy-paste-latex-commands/) · [BibTeX の同期](https://paperpile.com/h/sync-bibtex-files/) · [Overleaf との連携](https://paperpile.com/h/overleaf/)
