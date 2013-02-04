....:....|....:....|....:....|....:....|....:....|....:....|....:....|....:....|

GGGenome《ゲゲゲノム》
======================

塩基配列を高速に検索するサービスです。数塩基のミスマッチや挿入欠失を許容した検索も可能です。

+ http://GGGenome.dbcls.jp/  
  本レポジトリにあるCGIが実際に稼働しています。


サンプル画像
-----

![スクリーンショット]
(http://g86.dbcls.jp/~meso/meme/wp-content/uploads/2013/02/GGGenome_screen.png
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
    'refseq' - RefSeq complete RNA, release 57 (Jan, 2013)  
    'ddbj' - DDBJ release 89.0 (Jun, 2012)  
    デフォルト: hg19

+ _K_ (オプション):  
    Maximun number of mismatches and gaps.  
    デフォルト: 0

+ _SEQUENCE_ (必須):  
    塩基配列

+ _FORMAT_ (オプション):  
    'html' - HTML  
    'txt' - Tab delimited text  
    'json' - JSON object  
    デフォルト: html


ライセンス
--------

Copyright &copy; 2012-2013 Yuki Naito
 ([@meso_cacase](http://twitter.com/meso_cacase))  
This software is distributed under [modified BSD license]
 (http://www.opensource.org/licenses/bsd-license.php).
