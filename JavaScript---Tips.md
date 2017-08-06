# このページは？
JavaScript で重要そうなものを、つらつら書いていきます。

# コーディングのTips

## 言語仕様

以下のページが、言語仕様の日本語訳のページ。勉強する。  
https://developer.mozilla.org/ja/docs/Web/JavaScript

## var変数は非推奨
ES5 か ES6 からか、var変数宣言は非推奨になった。(ES5, ES6 は JavaScript のバージョン. )  
代わりに let, const を使うべき。  

参照： https://sbfl.net/blog/2016/07/14/javascript-var-let-const/

varとlet・constの違いは、前者(var) は関数スコープ、後者(let・const) はブロックスコープであること。  
例えば以下のようなコードがあった時に、varはプログラマの直観とは異なる動きをする。

```
function f() {
  var x = 1;
  console.log(x);
  {
    var x = 2;
    console.log(x);
  }
  console.log(x);
}
f()
// 出力：
// 1
// 2
// 2
```

## Strict モード
https://developer.mozilla.org/ja/docs/Web/JavaScript/Strict_mode

Strictモードとは、危険 or めちゃくちゃな書き方ができるコードを抑制するモード。  
単に `"use strict";` という1行をスクリプトに追加するだけで、そのスクリプト内で Strictモードを ON にできる。

`"use strict";` の1行を追加する位置によって、Strictモードの適用範囲が異なる。
* スクリプトの先頭に追加: スクリプト全体に適用
* 関数の先頭に追加: 関数内にのみ適用

[メリット]
Strictモードを ON することによって、従来は受け入れられていた入力ミスをエラーに変換してくれるので、実行時の潜在バグのリスクが抑えられる。

## 即時関数
よく見る下記のコードは、即時関数というらしい。(無名関数、ラムダ式とも言う？)  
```
(function () {
    //処理
}());
```
使用する目的はスコープの汚染を防ぐため。  

JavaScriptでは、スコープは
* グローバルスコープ
* 関数スコープ

の2種類しかなく、一時変数を定義する場合は関数内に定義するしかない。  
即時関数は、有効範囲の狭い変数をグローバルっぽく定義するために使う。(C言語でいうファイルローカル変数と同じようなもの)

参照元: http://qiita.com/katsukii/items/cfe9fd968ba0db603b1e

備考)  
JavaScriptのスコープに関しては以下が参考になる。  
http://yume-build.com/blog/archives/35

## 変数名の「$」について
「$」から始める変数名を見かけるが、言語仕様的には特に意味はなく、普通のアルファベット1文字として同様に扱われる。
基本、「$」は命名規則用の記号の模様。

## 「.prototype」について
新規に関数を生成すると、自動的に「.prototype」プロパティが生成される。

例えば以下のような関数を生成した時点で、proto.prototypeプロパティが自動で生成される。
```
function proto() {} //proto.prototypeは自動で生成
```

.prototypeプロパティは、親への参照を保持するためのプロパティで初期値は空になっている。
親としたい関数を.prototypeプロパティに代入することで、子の関数から親の関数が使用できるようになる。

参照：
http://qiita.com/takeharu/items/809114f943208aaf55b3


---
# JavaScriptについて

## Java と JavaScript は全く関係ない
Javaという名前が入っているが、Javaとは根本的に異なる言語。  
単に、作った時に Java が流行っていたという理由で JavaScript と名前になっているだけ。  
そのため、名前が似ている以外に共通点はないと思ってよい。

## JavaScript の正式名称は ECMAScript

現在は、JavaScript は ECMAScript という名前に変わっている。  
2017/07時点では、ES6 が最新仕様。

なお、ES5 から ES6 にアップデートされた際に大幅に言語仕様が変わっているため、"Javascript" でググったときに、ES5 について書かれてるのか ES6 について書かれてるのか、ちゃんと区別しないと的外れの情報を収集することになる。  
参考URL: https://www.wikiwand.com/ja/ECMAScript

## JavaScript の実行環境

**JITコンパイラ とは:**  
JavaScriptは、Script の名の通りもとはインタプリタで実行するものだったが、近年は実行速度の改善のため JITコンパイラ(Just-In-Time Compiler) でコンパイルしてから実行されるようになった。

インタプリタ方式では命令単位で機械語に翻訳するが、JITコンパイラはコードのまとまり毎に機械語に翻訳していくため、実行速度に優れる。  
ただし、プログラム起動時間までのオーバーヘッドが大きい、実行時にメモリを多く食うなどのデメリットもある。

**Node.js とは:**  
[背景]  
Webアプリケーションを作成する場合、クライアント側・サーバー側それぞれプログラムを実装し実行させる必要がある。

![](https://github.com/Haru-186/SoulManipulator/wiki/images/nodejs.png)

クライアント側の Webブラウザで実行できるプログラムは、現状 JavaScript しか存在しない。  
一方サーバー側では、CGIというサーバー上でプログラムを実行する仕組みがあるものの JavaScriptエンジンが含まれていないので、サーバー側では JavaScript が実行できなかった。  

そこで、どちらも JavaScript で開発できるようにすべく生み出されたのが Node.js という JavaScript を実行するための環境。(末尾に`.js`とついているが、JavaScriptの拡張子とは無関係である)

[追加説明]  
Node.js と JavaScriptエンジンはほぼイコールだが、前者は Packageマネージャを含んでいる点で異なる。  
(PackageManager: package化された JavaScript を管理する。全世界で共通の仕様で、誰が作った package でも管理できる. 通称 npm)

Node.jsは Chrome に搭載されている`V8`という JavaScriptエンジンを使用している。

参照:  
Webブラウザ毎の JavaScriptエンジン  
https://tsuchikazu.net/phantomjs-browser-javascript-engine/
