# IPython とは
[公式チュートリアル](http://ipython.org/ipython-doc/stable/interactive/tutorial.html)
[IPythonの使い方](http://qiita.com/5t111111/items/7852e13ace6de288042f)

もともとPythonにあった対話型シェルを強力に拡張したもの

# 主な拡張機能
### タブ補完
何でも補完できる
* 変数、関数、オブジェクト、メソッドの名前
    - Pythonは完全なオブジェクト指向言語であり、変数、関数、メソッド、パッケージすべてがそもそもオブジェクトである
* インポートするときのパッケージの名前
* ファイル、ディレクトリの名前

### ヘルプ
hogeについて知りたければ`hoge?`と打つ。より詳細な情報は`hoge??`

### マジック関数
IPython独自の対話型コマンド。1行を引数とするラインマジックと、続く何行かを引数とするセルマジックの２種類がある
* ラインマジックは`%hoge`、セルマジックは`%%hoge`という命名規則
* 例えばtimeitマジックは実行時間を計測できる。ある文piyoの実行時間を計測するには
```python
In [1]: %timeit piyo
```
と打つ。複数の文piyo1, piyo2, piyo3全体の実行時間を計測するには、
1文づつ入力して最後にEnterで打ち切る:
```python
In [1]: %%timeit piyo1
   ...: piyo2
   ...: piyo3
   ...:
```
ヘルプ`?`はマジック関数にも使えるので`%hoge?`と聞いてみよう

行単位のマジックとセル単位のマジック


* 行頭に!をつけるとシェルスクリプトが使える
    - `lst = !ls` のようにシェルスクリプト(例えばls)の出力結果をリストに保存したりできる

### シンタックス・ハイライティング


---

### Version履歴の概要
ver|year
---|---
start|2001
1.0|2013.03
2.0|2014.04
3.0|2015.02

作者[Fernando Perez](http://fperez.org/) (素粒子理論Ph.D) は現在UC Berkeleyでニューロイメージングの研究してる

### Jupiter プロジェクトへ
2014年夏頃より、IPythonは言語に依存しないより大きなプロジェクトJupiterへと発展
* Jupiter: 言語に依らないウェブベース対話型計算プラットフォーム
* Julia, Python, Rをもじった命名だが、[現在の対応言語](https://github.com/ipython/ipython/wiki/IPython-kernels-for-other-languages)は30を超えている。IJulia, IPython, IRKernelの他、IHaskell, IRuby, IGo, IScala, IErlang, IPerl, IMatlab, IJavascriptなど他多数