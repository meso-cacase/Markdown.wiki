difff
======================

説明

必要なもの
+ PerlのCGIが動く
+ diffコマンドが実行可能
+ /tmp/ などにFIFOを作成できる

```bash
% QUERY_STRING="sequenceA=hogehoge&sequenceB=hagehage"; export QUERY_STRING
```

使い方
------
### インライン ###
インラインのコードは、バッククォート (`` ` ``) で囲みます。

### ブロックレベル ###

```html
<script type="text/javascript" src="jquery.min.js"></script>
<script type="text/javascript">
$(function() {
    alert($); /* 先頭に4文字のスペース、
                 もしくはタブを挿入します */
});
</script>
```

パラメータの解説
----------------
リストの間に空行を挟むと、それぞれのリストに `<p>` タグが挿入され、行間が
広くなります。

```python
def MyFunction(param, ...)
```

+   **`param1`** :  
    _パラメータ1_ の説明

+   **`param2`** :  
    _パラメータ2_ の説明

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