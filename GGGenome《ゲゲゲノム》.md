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

```
http://GGGenome.dbcls.jp/DATABASE/K/SEQUENCE[.FORMAT]
```

+ _DATABASE_ (オプション):  
    'hg19' - ヒトゲノム GRCh37/hg19 (Feb, 2009)  
    'mm10' - マウスゲノム GRCm38/mm10 (Dec, 2011)  
    'rn5'  - ラットゲノム RGSC 5.0/rn5 (Mar, 2012)  
    'dm3'  - キイロショウジョウバエゲノム BDGP Rel. 5/dm3 (Apr, 2006)  
    'ce10' - 線虫ゲノム WS220/ce10 (Oct, 2010)  
    'refseq' - RefSeq complete RNA release 57 (Jan, 2013)  
    'ddbj' - DDBJ release 89.0 (Jun, 2012)  
    デフォルト: hg19

+ _K_ (オプション):  
    許容するミスマッチ/ギャップの数  
    デフォルト: 0

+ _SEQUENCE_ (必須):  
    塩基配列

+ _FORMAT_ (オプション):  
    'html' - HTML系s気  
    'txt' - タブ区切りテキスト  
    'json' - JSON形式  
    デフォルト: html


ライセンス
--------

Copyright &copy; 2012-2013 Yuki Naito
 ([@meso_cacase](http://twitter.com/meso_cacase))  
This software is distributed under [modified BSD license]
 (http://www.opensource.org/licenses/bsd-license.php).
