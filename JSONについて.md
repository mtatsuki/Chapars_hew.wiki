# JSON形式とは
JavaScriptの処理の中でオブジェクトを記述するためのデータ形式  
今回はPHPで受け取ったDBの値をJSON形式にして使ってる。

# 形状

```txt
{
    “食べ物”: [
        ”果物”：“バナナ”, 
        ”野菜”：”キャベツ”, 
        ”お肉”：”牛肉”
    ]
}
```

* 「キーと値」はコロン(:)で区切る。
* 「キーと値」のペアとペアの間はカンマ(,)で区切る。
* 複数の値を登録する際は、角括弧[…]の中に記述し、値をカンマ(,)で区切る。
  
# JSON形式に変換
1. [json_encode関数を使用して値をJSON形式に変換する方法](#1json_encode関数を使用して値をJSON形式に変換する方法)
2. [JSON形式のデータを取得する方法](#2 JSON形式のデータを取得する方法)


## 1json_encode関数を使用して値をJSON形式に変換する方法
### json_encode関数
指定した値をJSON形式に変換した文字列を返します。  
処理が失敗した場合はFALSEを返します。

~~~php: .php
<?php
string json_encode( $値 [, JSON定数 [, 深さ = 512 ]] )
?>
~~~

JSONの定義済み定数については、以下のPHPマニュアルで詳しく解説しています。  
http://php.net/manual/ja/json.constants.php

見本

~~~php
<?php
$array = ['€', 'http://example.com/some/cool/page', '337'];
$good  = json_encode($array,  JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_NUMERIC_CHECK  JSON_PRETTY_PRINT | JSON_FORCE_OBJECT);

// $good would be ["€","http://example.com/some/cool/page",337]
?>
~~~

すべて文字コードをUTF-8にエンコードされていなければいけない。

## 2JSON形式のデータを取得する方法
### json_decode関数
JSON形式でエンコードされたデータを、デコードしてPHPで扱える変数に変換するには、json_decode関数を使用する。

~~~php
<?php

//配列を作成
$fruits_array = ['key1'=>'value1',
                 'key2'=>'value2',
                 'key3'=>'value3'
                ];
 
//配列をJSON形式に変換
$jsonstr =  json_encode($fruits_array);
 
//JSON形式のデータをデコードする
$fruits = json_decode($jsonstr, true);
 
print_r($fruits);

Array
(
    [key1] => value1
    [key2] => value2
    [key3] => value3
)
?>
~~~

出力

~~~php
<?php
Array
(
    [key1] => value1
    [key2] => value2
    [key3] => value3
)
?>
~~~


