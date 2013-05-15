統合遺伝子検索GGRNA
======================

遺伝子をGoogleのように検索できるウェブサービスです。  

+ http://GGRNA.dbcls.jp/test/  
  本レポジトリにあるCGIが実際に稼働しています。

なお、本レポジトリはGGRNAのウェブインターフェース部分です。  
ユーザからのリクエストを受け付け、検索を実行するサーチャにクエリを  
発行し、得られたデータを処理してユーザに検索結果を返します。


サンプル画像
-----

+ http://GGRNA.dbcls.jp/test/hs/RNase+%22PAZ+domain%22  
  "RNase" および "PAZ domain" をともに含むヒト遺伝子を検索

![スクリーンショット]
(http://g86.dbcls.jp/~meso/meme/wp-content/uploads/2013/02/GGGenome_screen.png
"GGRNA《ゲゲゲノム》スクリーンショットHTML")

+ http://GGRNA.dbcls.jp/test/hs/RNase+%22PAZ+domain%22.json  
  上記の結果をJSONで取得

![スクリーンショット]
(http://g86.dbcls.jp/~meso/meme/wp-content/uploads/2013/02/GGGenome_json.png
"GGRNA《ゲゲゲノム》スクリーンショットJSON")


検索結果へのリンク (REST API仕様)
------

下記のように検索クエリとURIとが対応しています。

**URI:** http://GGGenome.dbcls.jp/db/k/sequence[.format][.download]
http://GGRNA.dbcls.jp/test/DIV/SPE/QUERY[.FORMAT][.download]

+ *DIV* : DDBJにおける分類 (Division)  
  詳しくは http://www.ddbj.nig.ac.jp/sub/locus-j.html#division を参照
  + 由来生物種に基づく分類
    HUM PRI ROD MAM VRT INV PLN BCT VRL PHG
  + 生物種に基づかない分類
    PAT ENV SYN EST TSA GSS HTC HTG STS UNA CON
  + REFSEQ - RefSeq中の配列 
  + ALL    - 上記のすべて (省略時のデフォルト)
+ *SPE* : 生物種  



  省略時のデフォルト: 0
+ *QUERY* : 塩基配列 (省略不可)
+ *format* : 検索結果のフォーマット  
  'html' - HTML (省略時のデフォルト)  
  'txt' - タブ区切りテキスト  
  'json' - JSON
+ *download* : 検索結果をファイルとしてダウンロード (txt, jsonのみ)

**例1:** http://GGGenome.dbcls.jp/ce10/1/GCAAGAAGAGATTGC

+ 線虫ゲノム ce10 に対して
+ 1 ミスマッチ/ギャップまで許容して
+ GCAAGAAGAGATTGC を検索し
+ html (省略時のデフォルト) で結果を返す

**例2:** http://GGGenome.dbcls.jp/refseq/GCAAGAAGAGATTGC.txt

+ RefSeq complete RNA (refseq) に対して
+ ミスマッチ/ギャップを許容せず (省略時のデフォルト)
+ GCAAGAAGAGATTGC を検索し
+ タブ区切りテキスト (txt) で結果を返す


サーチャ
-----

検索クエリの実行はサーチャで行なっています。サーチャでは、接尾辞配列  
によるインデックスをSSDに保持することによって  
見落としなく、きわめて高速に実行します。  
サーチャプログラムはプリファードインフラストラクチャー
([PFI](http://preferred.jp/)) が開発しており、  
[@meso_cacase](http://twitter.com/meso_cacase)
が評価およびデバッグに協力しています。


関連プロジェクト
--------

+ 統合遺伝子検索GGRNA (http://GGRNA.dbcls.jp/)  
  遺伝子をGoogleのように検索できるウェブサーバ
  → [紹介記事](http://first.lifesciencedb.jp/from_dbcls/e0001)


ライセンス
--------

Copyright &copy; 2012-2013 Yuki Naito
 ([@meso_cacase](http://twitter.com/meso_cacase))  
This software is distributed under [modified BSD license]
 (http://www.opensource.org/licenses/bsd-license.php).
