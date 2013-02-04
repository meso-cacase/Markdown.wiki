GGGenome《ゲゲゲノム》
======================

ゲノムなどの塩基配列を高速に検索するウェブツールです。

+ http://GGGenome.dbcls.jp/  
  本レポジトリにあるCGIが実際に稼働しています。

数塩基のミスマッチや挿入・欠失を許容した塩基配列の検索が可能です。  
検索結果はHTMLで表示するほか、タブ区切りテキストやJSON形式で提供します。

検索を実行する曖昧検索サーバが別に必要です。


サンプル画像
-----

+ http://GGGenome.dbcls.jp/2/GCAAGAAGAGATTGCCCA  
  ヒトゲノムに対して2ミスマッチ/ギャップ以内でGCAAGAAGAGATTGCCCAを検索

![スクリーンショット]
(http://g86.dbcls.jp/~meso/meme/wp-content/uploads/2013/02/GGGenome_screen.png
"GGGenome《ゲゲゲノム》スクリーンショット")

+ http://GGGenome.dbcls.jp/2/GCAAGAAGAGATTGCCCA.json  
  上記の結果をJSON形式で取得

![スクリーンショット]
(http://g86.dbcls.jp/~meso/meme/wp-content/uploads/2013/02/GGGenome_json.png
"GGGenome《ゲゲゲノム》スクリーンショット")


REST API仕様
------

下記のように検索クエリとURIとが対応しています。

**URI:** http://GGGenome.dbcls.jp/<font 
  color=red>db</font>/<font 
  color=blue>k</font>/<font 
  color=green>sequence</font>[.<font 
  color=magenta>format</font>]

+ <font color=red>*db*</font> : 塩基配列データベース  
  'hg19' - ヒトゲノム [GRCh37/hg19 (Feb, 2009)]
           (http://hgdownload.soe.ucsc.edu/goldenPath/hg19/bigZips/)
           (省略時のデフォルト)  
  'mm10' - マウスゲノム [GRCm38/mm10 (Dec, 2011)]
           (http://hgdownload.soe.ucsc.edu/goldenPath/mm10/bigZips/)  
  'rn5'  - ラットゲノム [RGSC 5.0/rn5 (Mar, 2012)]  
           (http://hgdownload.soe.ucsc.edu/goldenPath/rn5/bigZips/)  
  'dm3'  - キイロショウジョウバエゲノム [BDGP Rel. 5/dm3 (Apr, 2006)]  
           (http://hgdownload.soe.ucsc.edu/goldenPath/dm3/bigZips/)  
  'ce10' - 線虫ゲノム [WS220/ce10 (Oct, 2010)]  
           (http://hgdownload.soe.ucsc.edu/goldenPath/ce10/bigZips/)  
  'refseq' - [RefSeq complete RNA release 57 (Jan, 2013)]  
           (ftp://ftp.ncbi.nlm.nih.gov/refseq/release/complete/)  
  'ddbj' - GenBank/EMBL/DDBJ国際塩基配列データベース
           [DDBJ release 89.0 (Jun, 2012)]  
           (ftp://ftp.ddbj.nig.ac.jp/ddbj_database/ddbj/)  

+ <font color=blue>*k*</font> : 許容するミスマッチ/ギャップの数  
  省略時のデフォルト: 0

+ <font color=green>*sequence*</font> : 塩基配列 (省略不可)

+ <font color=magenta>*format*</font> : 検索結果のフォーマット  
  'html' - HTML形式 (省略時のデフォルト)  
  'txt' - タブ区切りテキスト  
  'json' - JSON形式  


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
