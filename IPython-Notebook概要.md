IPython Notebookは、IPythonの「カーネル（計算実行部分）／フロントエンド（ユーザーインターフェース）」モデルにおける１つのフロントエンド。特徴：
* 従来のコンソール画面よりも自由度の高いMathematicaノートブック的なインターフェース
* Webアプリケーションである

コードの開発や実行、データ処理をブラウザ上で対話的に行いながら、入力コードや出力結果（matplotlibライブラリによる図など）からなる*ノートブック*ファイル（.ipynbファイル）を作成できる
* LaTeXの数式やHTML、Markdown文法など多くの記述方法をサポート
* 内部はテキスト形式のJSON(JavaScript Object Notation)ファイルであり、IPythonをインストールせずに見られるし、バージョン管理が容易
* nbconvertコマンドにより、HTML, LaTeX, PDF, スライドショーなど様々な形式に変換できる
* ノートブック共有サービス[nbviewer](http://nbviewer.ipython.org/)で固有のウェブページとして公開・共有できる

---

# 資料集
### 公式ドキュメント
* [The IPython Notebook](http://ipython.org/ipython-doc/stable/notebook/notebook.html)

これも[IPython Notebook版](http://nbviewer.ipython.org/github/ipython/ipython/blob/master/examples/Notebook/Index.ipynb)に移行中らしい

---
# 使い方
* `ipython notebook`と打てばブラウザ上でダッシュボード画面が開く。ファイル一覧（ダッシュボード画面のFilesタブ）からノートブックを新規作成するか既存のノートブックを開く
    - 画面の一番上のロゴの右に出ているファイル名（デフォルトではUntitledとか）は直接編集できる
* ノートブックはカーネル（計算実行部分）に接続している。プロセス一覧（ダッシュボード画面のRunningタブ）でShutdownボタンを押さない限り、ノートブックを閉じてもカーネルはアクティブのまま。再びノートブックを開けばそのカーネルに再接続する


# セル
ノートブックは、*セル*と呼ばれる文章入力フィールドを並べたもの。セルは４種類
* Codeセル
    - コードを書く部分。デフォルトの言語はPython
    - セルを実行するとカーネルで計算され、計算結果がセルの出力として下に表示される。計算結果はテキストのみならず、図（matplotlibのプロット）やHTMLの表（pandasのデータ）などさまざま
* Markdownセル
    - 文書を書く部分。HTMLやマークダウン文法、LaTeX(MathJax)が使える。$ではさむとインライン数式、$$ではさむと別行立ての数式が書けるほか、\\begin{equation}...\\end{equation}や\\begin{align}...\\end{align}といった標準的な数式環境も使えたり、\\newcommandでLaTeXマクロを定義できる
    - セルを実行するとmarkdwonやtexが実行されhtml文章に埋め込まれる
* Rawセル
    - 直接出力に書くことができる。実行されない
* Headingセル
    - 見出しを書く部分。大きさは６段階