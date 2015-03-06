# 資料集
Pythonの進化は速いので古い解説は避けよう。
特に、数年以上前だとPython 2系の解説が多いんだけどPython 2系は今のPython 3系と互換性がないので避けるか注意して読もう

### [公式ドキュメント](http://docs.python.jp/3/)
* [チュートリアル](http://docs.python.jp/3.4/tutorial/)
* [言語リファレンス](http://docs.python.jp/3/reference/)
* [標準ライブラリ](http://docs.python.jp/3.4/library/)

### サイト
* [Dive into Python 3 日本語版](http://diveintopython3-ja.rdy.jp/)
    - 99円のKindle版も買っとくと便利
* [Python 入門](http://python.keicode.com/)
* [Free Python Books](http://www.onlineprogrammingbooks.com/python/)
    - ある人曰く、"An Introduction to Python", "Become a Code Breaker with Python",　"Programming Computer Vision with Python"がおすすめらしい（見てすらいない顔）
* [朱鷺の杜Wiki Python](http://ibisforest.org/index.php?python)

### 書籍
* "Programming in Python 3 (2nd Edition)", 2009
    - 2nd Editionの和訳はまだ出てないっぽい
* "Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython", 2012
    - [英語pdf版](http://it-ebooks.info/book/1041/)は無料。和訳本は 『Pythonによるデータ分析入門 ―NumPy、pandasを使ったデータ処理』
* "SciPy and NumPy",2012
    - 和訳はまだ出てないっぽい。[pdf版](http://it-ebooks.info/book/1280/)は無料

---

# 環境を導入しよう (主にWindows)
### Pythonをインストールしよう
[Python for Windows インストールメモ](http://www.aoki.ecei.tohoku.ac.jp/~ito/python_windows.html)を見るとよいよ
* 公式サイトから最新版のインストーラをダウンロードしてインストール
* コマンドラインシェルでPythonを使えるようにしたいので、インストールしたフォルダ(C:\\Python\*\*など)　とその中のScriptsフォルダ(C:\\Python\*\*\Scriptsなど)　のパスを通す
    - コマンドラインシェル: Windowsではコマンドプロンプトのこと。以下シェル 
    - パスを通す: シェルでどのディレクトリにいてもそのファイルを実行できるようにすること
        + Win8.1なら、スタートを右クリック→システム→システムの詳細設定→環境変数で、環境変数PATH(なければ作る)にインストールしたフォルダとScriptsフォルダの場所を書き加えればよし。今のように要素が複数ある時は要素を;で区切ってC:\\Python\*\*;C:\\Python\*\*\Scriptsなどと書く
        + パスが通っているかどうかは、シェルで`path`と打って全てのpathを表示してみれば分かる

こうして、シェルで`python`と打つとPython標準の対話型シェルが起動するようになる。
でもIPythonの対話型シェルipythonの方が強力なのでIPythonパッケージを導入していこう

### パッケージ管理ソフトを使おう
Pythonの売りは豊富なパッケージ。
パッケージの一覧は[PyPI](https://pypi.python.org/pypi) (Python Package Index) で見られるけど、
ここからいちいち人間がパッケージをインストールやアップデートするのは大変。
そこで、パッケージ管理ソフトとよばれる「パッケージを自動で検索してインストールやアップデートしてくれるパッケージ」を使う。
* 「モジュール」とは再利用できるコードのファイルのことで、「パッケージ」とはたくさんのモジュールをディレクトリ構造にまとめて１つの再利用可能な部品のようにしたディレクトリのことっぽい

パッケージ管理ソフトにも幾つかあり、2015年1月時点での決定版はpip。
昔はダウンロードしてインストールするのに苦労してたみたいだけど、Python3.4以降には元からpipが入っているので今や何もしなくてよし
* もはや詳しく知る必要がなくなったわけだけど、詳しくは[Python パッケージ管理技術まとめ (pip, setuptools, easy_install, etc)](http://www.yunabe.jp/docs/python_package_management.html) を参照
* pipは既にパスを通してあるScriptsフォルダに入ってるので、シェルで`pip`と打つと起動して使い方が表示される

### pipを使おう
使い方は`pip`と打てば出る。fugaコマンドの使い方はヘルプオプション`-h`をつけて`pip fuga -h`と打てば出る。
[pipの使い方 (2014/1バージョン)](http://tdoc.info/blog/2014/01/15/pip.html)が詳しい

よく使うものまとめ
* パッケージhogeをインストール: `pip install hoge`
* パッケージhogeをアップデート: `pip install -U hoge`
   - pipを最新版にするためにさっそく　`pip install -U pip`してみよう
* パッケージhogeをアンインストール: `pip uninstall -U hoge`
* インストール済パッケージ一覧: `pip freeze` または `pip list`(こちらはpipとsetuptoolsも表示される)
   - freezeでは、"パッケージ==バージョン"というフォーマット(要件フォーマット)で表示される。同じパッケージを全部インストールしたい他のパソコンがあるときは、この一覧をtxtファイルにして渡し、要件オプション`-r`を使って`pip install -r hoge.txt`とすればよい

### パッケージをインストールしよう
* IPython関連すべて: `pip install ipython[all]`

これでシェルに`ipython`と打てばIPythonの対話型シェルipythonが起動するようになる。IPython Notebookを起動するには`ipython notebook`

---

### Version履歴の概要
ver|year
---|---
0.9|1991
1.0|1994
2.0|2000
3.0|2008
---|---
3.3|2012.09
3.4|2014.03

作者はオランダ人のグイド Guido van Rossum (2005-2012 Google, 2013- Dropbox)

Pythonを使っている有名なサービス: YouTube, Dropbox, Instagram, Reddit, edX