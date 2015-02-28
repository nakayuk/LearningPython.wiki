# IPython とは
[公式チュートリアル](http://ipython.org/ipython-doc/stable/interactive/tutorial.html)

もともとPythonには対話型シェルがあったが、それを強力に拡張したもの。

[IPythonの使い方](http://qiita.com/5t111111/items/7852e13ace6de288042f)
* 強力なタブ補完。インポートするパッケージ名、インポートしたパッケージの中身、自分で宣言した変数、ファイル/ディレクトリ名
* オブジェクト名に?や??を付けると詳細な情報が得られる
* 行頭に!をつけるとシェルスクリプトが使える
    - `lst = !ls` のようにシェルスクリプト(例えばls)の出力結果をリストに保存したりできる
* コード・ハイライティング

---
<img src="/cgi-bin/mimetex.cgi?F(x)=\int{f(x)}\,dx"
      alt="F(x)=integral f(x)dx">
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
* Jupiter: のさまざまな言語による、データサイエンスのためのウェブベース対話型計算プラットフォーム
* Julia, Python, Rをもじった命名。[現在の対応言語](https://github.com/ipython/ipython/wiki/IPython-kernels-for-other-languages)はHaskell, Ruby, Go, Scala, Erlang, Perl, Matlab, Javascriptなど他多数

将来的には、IPythonはJupiterのPython担当部分として位置づけられるそうだ