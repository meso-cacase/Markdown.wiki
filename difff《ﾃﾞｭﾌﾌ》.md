difff《ﾃﾞｭﾌﾌ》
======================

日本語対応で簡単に差分が確認できるWebベースのテキスト比較ツールです。

+ http://altair.dbcls.jp/difff/  
  テキスト比較ツール difff《ﾃﾞｭﾌﾌ》


動作条件
------

+ PerlのCGIが動作すること
+ diffコマンドが実行可能
+ /tmp/ などにFIFOを作成できる


使い方
------

```bash
% QUERY_STRING="sequenceA=hogehoge&sequenceB=hagehage"; export QUERY_STRING
```


使用例：Mac OS Xでの利用
------

```perl
#!/usr/local/bin/perl
```

→ Perlのパスを調べて記載

```perl
my $diff_cmd = '/usr/bin/diff' ;  # diffコマンドのパス
```

→ diffコマンドのパスを調べて記載




関連情報
--------

+ http://altair.dbcls.jp/difff/  
  テキスト比較ツール difff《ﾃﾞｭﾌﾌ》
+ http://gigazine.net/news/20120416-difff/  
  GIGAZINEで difff《ﾃﾞｭﾌﾌ》が紹介されました：  
  日本語対応で簡単に差分が確認できるテキスト比較ツール「difff(デュフフ)」


ライセンス
--------

Copyright &copy; 2004-2012 Yuki Naito
 ([@meso_cacase](http://twitter.com/meso_cacase))  