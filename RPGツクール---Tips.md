# このページは？
RPGツクールMV で開発するうえで、知っておいた方がいいことを書いていきます。

# Tips

## 6つの重要な JavaScript

* rpg_core.js
* rpg_managers.js
* rpg_scenes.js
* rpg_sprites.js
* rpg_windows.js
* rpg_object.js

それぞれの役割は以下。(http://ktnhmv.jugem.jp/?eid=12 からの丸パクリ)

rpg_core.js　すべてを取り決める社長率いる総務部  
rpg_manager.js　音楽や画像などの配置、各社員の役割を管理する人事部  
rpg_scenes.js　「こういう時はこうする」「そういう時はこうする」と考え指示する脚本担当  
rpg_sprites.js　キャラクターやモンスターの形・色・位置・動き・エフェクトなどを決める演出担当  
rpg_windows.js　メニューやウィンドウ画面などの位置・大きさ・載せる内容などを決める書記担当  
rpg_object.js　全ての部署が共通で使えるお道具箱  

プラグインを作るときは、フックする関数を探す際に上記のいずれかからあたりを付けて探していく。

## rpg_managers.js
定義されてる関数シンボル。

* AudioManager
* BattleManager
* ConfigManager
* DataManager
* ImageManager
* PluginManager
* SceneManager
* SoundManager
* StrageManager
* TextManager