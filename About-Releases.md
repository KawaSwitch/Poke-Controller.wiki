# Versions
2020/01/09 **v1.0-alpha**  
2020/01/24 **v1.0-beta**  
2020/02/10 **v1.0-beta-2**  

See details at [Release Page](https://github.com/KawaSwitch/Poke-Controller/releases)   
追加要望やバグ報告等は[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)へお願いします  

# Roadmap  
## v1.0
**Release Date: 2月最終週～3月前半**  
卒論関係で一旦開発頻度が大幅に減ります  

pre-Release +  
- コマンドのオプション機能（未）  
繰り返し回数や終了条件, その他コマンド特有のオプションをスタート時に別ウィンドウで設定  
- コマンド管理法変更（PR [#12](https://github.com/KawaSwitch/Poke-Controller/pull/12)）  
pythonファイル形式で特定ディレクトリに分割保存  
主にローカルでの微調整やコマンド管理を行いやすくするため  
- .exeファイル配布  
v1.0よりリリース毎に.exeファイルでの配布も合わせて行うようになります  
WindowsOSではpython環境の構築の必要が無くダブルクリックで手軽に実行できます  
コマンドの使用/作成, コントローラなど既存のすべての機能をサポートします  

その他細かなバグ修正/改良  

## v1.0 minor upgrades
- 卵自動孵化 画像認識 改良  
- OCR(文字認識)機能 追加/改良  
とりあえずはtesseractのデフォルトデータを使用予定  
- 画像認識機能 改良  
既存画像認識の補助メソッドなど  
- コマンド 追加/改良  

## v2.0  
- 操作記録機能(マクロ)  
記録期間内の操作の再現と可視化  
- MCUコマンド生成とmake/書き込み  
pythonで記述/動作チェックして変換&書き込む構想  
ループをサポートし変数は多分サポートしない  
- Twitterとの連携(通知/操作など)  
通知やツイートに対する操作などを連携するメソッドの提供  
- 特徴量マッチング  
- コマンド 追加/改良  

## 未定  
- Pythonコマンド作成 GUI化  
