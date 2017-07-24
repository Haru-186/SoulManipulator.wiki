![a](https://github.com/Haru-186/SoulManipulator/wiki/images/ICON.jpg)
![b](https://github.com/Haru-186/SoulManipulator/wiki/images/ICON.jpg)
![](/wiki/images/ICON.jpg)

<img src="https://github.com/Haru-186/SoulManipulator/wiki/images/ICON.jpg">

# このページは？
JavaScript で重要そうなものを、つらつら書いていきます。

# Tips

## 即時関数
よく見る↓のコードは、即時関数というらしい。  
```
(function () {
    //処理
}());
```
目的はスコープの汚染を防ぐためとのこと。  
javascriptでは、スコープは
* グローバルスコープ
* 関数スコープ
の2種類しかないため、一時変数を定義する場合は関数内に定義するしかない。　　
即時関数は、そういった有効範囲の狭い変数をグローバルっぽく定義するために使う。

参照元: http://qiita.com/katsukii/items/cfe9fd968ba0db603b1e