# Versions
2020/01/09 **v1.0-alpha**  
2020/01/24 **v1.0-beta**  
2020/02/10 **v1.0-beta2**  
2020/02/24 **v1.0-beta3**  

See details at [Release Page](https://github.com/KawaSwitch/Poke-Controller/releases)   
**追加要望**や**バグ報告等**は[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)へお願いします  

# Roadmap  
最新版の進捗の詳細は[Project](https://github.com/KawaSwitch/Poke-Controller/projects)を参照してください  

## v1.0
~**Release Date: 2月最終週～3月前半**~  
個人的な事情により大幅に遅れていますが, 更新予定.

pre-Release +  
- コマンドのオプション機能（未）  
繰り返し回数や終了条件, その他コマンド特有のオプションをスタート時に別ウィンドウで設定  

その他細かなバグ修正/改良  

## v1.0 minor upgrades
- 卵自動孵化 画像認識 改良  
- OCR(文字認識)機能 追加/改良  
とりあえずはtesseractのデフォルトデータを使用予定  
- 画像認識機能 改良  
既存画像認識の補助メソッドなど  
- コントローラ入力の追加  
PC側へコントローラを接続し操作  
- コマンド 追加/改良  

## v2.0  
- 操作記録機能(マクロ)  
記録期間内の操作の再現と操作した記録の可視化/コード化  
- MCUコマンド生成とmake/書き込み  
pythonで記述/動作チェックして変換&書き込む構想  
ループをサポートし変数は多分サポートしない  
- Twitterとの連携(通知/操作など)  
通知やツイートに対する操作などを連携するメソッドの提供  
- 特徴量マッチング  
- コマンド 追加/改良  

## 未定  
- Pythonコマンド作成 GUI化  
