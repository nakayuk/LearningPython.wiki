* [公式チュートリアル](http://ipython.org/ipython-doc/stable/interactive/tutorial.html)
* [IPythonの使い方](http://qiita.com/5t111111/items/7852e13ace6de288042f)
* [IPython Tips & Tricks](http://ipython.org/ipython-doc/stable/interactive/tips.html)

以下、主な機能について説明していく
* 機能の早見表 : [IPython quick ref sheets](https://damontallen.github.io/IPython-quick-ref-sheets/)

---

## タブ補完
何でも補完できる
* 変数、関数、オブジェクト、メソッドの名前
    - Pythonは完全なオブジェクト指向言語であり、変数、関数、メソッド、パッケージすべてがそもそもオブジェクトである
* インポートするときのパッケージの名前
* ファイル、ディレクトリの名前
* マジック関数(後述) の名前

## ヘルプ
hogeについて知りたければ`hoge?`あるいは`?hoge`と打つ
* Python標準シェルの`help()`関数より少し詳しい
* `hoge??`あるいは`??hoge`でより詳細な情報
* マジック関数(後述) にも使える

## マジック関数
IPython独自の対話型コマンド命令。その行1行を引数とするラインマジックと、続く何行かを引数とするセルマジックの２種類がある
* ラインマジックは`%hoge`、セルマジックは`%%hoge`という命名規則。ラインマジックの%は省略してもよい

例えばtimeitマジックは実行時間を計測できる。ある文piyoの実行時間を計測するには
```python
In [1]: %timeit piyo
```
あるいは
```python
In [1]: timeit piyo
```
と打つ。複数の文piyo1, piyo2, piyo3全体の実行時間を計測するには、
```python
In [1]: %%timeit piyo1
   ...: piyo2
   ...: piyo3
   ...:
```
と1文づつ入力して最後にEnterで打ち切る

マジック関数の種類は多すぎるのでよく使うものだけ覚えよう
* 各マジックの解説: [Built-in magic commands](http://ipython.org/ipython-doc/dev/interactive/magics.html)
* [よく使うマジック関数まとめ](マジック関数まとめ)

## 履歴の参照
カーソルキーの上下↑↓　In Out
_,__,___
%hist

## シェルコマンド
シェルコマンド`hoge`を使うには`!hoge`と打つ
* !!で結果を出力させる
* シェルコマンドとはUNIXシェルコマンドの略であって、Windowsのシェル（コマンドプロンプト）ではもともとシェルコマンドが使えない。
    - WindowsでもUNIXコマンドが使える環境であるCygwinを導入しよう。Cygwinのシェルを使ってもよいが、Cygwinをインストールしたフォルダ(C:\cygwinとかC:\cygwin64とか)の下の\binのパスを通せばコマンドプロンプトでも使えるようになる
    - Windows上のUNIX環境としてはCygwinを使うよりは仮想マシンとしてLinuxを使うのが主流になってきたけれど、プログラミングで使う上では動作の速さを優先してCygwinを使う方が良いと思われる
        + 仮想マシン: OSを他のOS上の１アプリケーションとして動作させたもの。近年はマシンパワーの向上により簡単にできるようになった。VMwareやVirtualBoxが有名

ある程度のシェルコマンドはラインマジックとして同様の機能のものが用意されており、これらは!無しで使えるしWindowsでもCygwin無しで使える。
ただ、標準的なシェルコマンドとは出力のフォーマットが少し違ったりする

* `pwd`　今いるディレクトリの場所を表示
* `ls`　ディレクトリ内のファイルの一覧を表示
* `cd`　ディレクトリの移動
* `pushd`/`popd`/`dirs`　実はディレクトリのスタックが用意されており、そのスタックを使うことで一時的に別のディレクトリに移動できる
    - `pushd` 今いるディレクトリを一時保存（スタックへ追加）してからディレクトリを移動
    - `popd` 最も最近一時保存したディレクトリへ戻る（スタックからは削除される）
    - `dirs`　一時保存したディレクトリの一覧（スタック）を見る
* `mkdir`　ディレクトリの新規作成
* `rmdir`　ディレクトリの削除
* `copy`　ファイルのコピー
* `echo`　文字列の表示

なぜかラインマジックに無いっぽいもの
* `mv`　ファイルやディレクトリの移動、名前変更
* `rm`　ファイルの削除


`lst = !ls` のようにシェルスクリプトの出力結果を変数に保存したりできる
* 筆者の環境では日本語のファイルやフォルダ名が文字化けしたりしててげんなり。Cygwinのせいかな

## その他
* シンタックス・ハイライティング
* 文末にセミコロン`;`をつけると出力`Out`を表示しない
* 終了するときに打つ`exit()`や`quit()`のカッコ`()`は省略できる

---

### Version履歴の概要
ver|year
---|---
start|2001
1.0|2013.03
2.0|2014.04
3.0|2015.02

作者[Fernando Perez](http://fperez.org/) (素粒子理論Ph.D) は現在U.C. Berkeleyでニューロイメージングの研究してる

### Jupiter プロジェクトへ
2014年夏頃より、IPythonは言語に依存しないより大きなプロジェクトJupiterへと発展
* Jupiter: 言語に依らないウェブベース対話型計算プラットフォーム
* Julia, Python, Rをもじった命名だが、[現在の対応言語](https://github.com/ipython/ipython/wiki/IPython-kernels-for-other-languages)は30を超えている。IJulia, IPython, IRKernelの他、IHaskell, IRuby, IGo, IScala, IErlang, IPerl, IMatlab, IJavascriptなど他多数

---
## 感想
IPythonはとても便利。Python標準の対話型シェルの完全な上位互換に見える

良いか悪いかは別として、IPythonはPythonの思想に完全には従ってはいない
* 2系から3系になるときにprint文をprint()関数にしたように、Pythonは文法体系の簡潔さ・統一性を重んじている。
マジック関数は便利だがその思想に逆行するように見える
    - これは著者の勝手な解釈だが、IPythonには「エディタやIDEで書く文法を対話型シェルに強制するのは合理的ではない」という思想があるように思える、IPython製作者がその思想を意識しているかどうかは別として。著者はPythonの思想にとても共感してきた人間だが、そのような思想ならばそれはそれで同意できる。実際、基本的にはマジック関数は対話型シェルで打つ使い捨てコードとしてしか使わない。他人に見せる部分ではなく自分とIPythonさえ分かれば良い部分なら可読性より利便性を優先しよう、というのはある程度納得のいく思想である

* 