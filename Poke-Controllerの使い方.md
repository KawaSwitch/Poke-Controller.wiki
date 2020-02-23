Poke-Controllerを動かすまでの準備と各種機能について説明します  
不明点があればお気軽に[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)まで  
<br>

# 準備
## 1. Poke-Controllerをダウンロードする  
以下のいずれかの方法で行えます  

**<直接ダウンロード>**  
- 安定版  
[リリースページ](https://github.com/KawaSwitch/Poke-Controller/releases)からAssets内のPoke-Controller.zipを取得  
zipファイルを解凍しておいてください  
こちらを選択した場合は**pythonの環境構築が不要**なので本手順の4番へ  
Windows OSの場合, かつ最新版の取得が必要でない場合はこちらがお勧めです  
※Windows OSでない場合はAssets内のSource code.zipを取得して本手順の2番へ  

- 最新版  
[ホーム](https://github.com/KawaSwitch/Poke-Controller)から以下のように取得  
![Home](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/github_home_marked.PNG)  
![Download ZIP](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/github_home_zip_download_marked.png)  
<br>

**<git使用>**  

gitのcloneコマンドを用いてクローンする  
`git clone https://github.com/KawaSwitch/Poke-Controller.git`  

<details>
<summary>自分で.hexファイルを作成する場合はこちら</summary>

clone時に--recursiveを付与することでmake用のLUFAが付いてきます  
`git clone --recursive https://github.com/KawaSwitch/Poke-Controller.git`  

もしくは自分でリポジトリから最新版なりを配置

</details>
<br>

更新の取得  
`git pull origin master`  
<br>

## 2. python3を実行できるようにする
python3を実行するための環境が必要になります  
ここではWindows10とAnacondaを用いる方法を示します(別OSは調べるか[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)へ)  
あくまで一例で他にも色々な環境の作り方がありますので気になる方は変えても大丈夫です  

1: Anacondaをインストール  
[ここ](https://www.anaconda.com/distribution/#download-section)から3.7の方を選択してダウンロード→インストール  

2: 下記画像のようにアプリを検索し"Anaconda Prompt"を開く  
![Anaconda Prompt](https://user-images.githubusercontent.com/41296626/72659081-7c1ce900-39fd-11ea-8ec7-91e5a45836ea.PNG)

3: Anaconda上にpython3の仮想環境を作成する  
`conda create -n [name] python=3.6`  
バージョン3.6でしか動かないパッケージがあるので指定  
[name]の部分は好きな仮想環境名に変更  

`conda activate [name]`  
作成した仮想環境へ移動する  
実行後に一番左の(base)が([name])と変わっていれば成功です  
<br>

## 3. 実行に必要なパッケージをインストールしていく  
Anaconda Promptを開いたまま次のように実行しすべてインストールする  
（[Y/n]のように聞かれたらYを入力してエンターか, そのままエンターを押す）  

`pip install opencv-python` (OpenCV)  
`pip install pynput` (pynput)  
`conda install pyserial` (pyserial)  
`conda install Pillow` (PIL)  

Windowsのみ  
`conda install -c pythonnet pythonnet` (pythonnet)  
<br>

## 4. マイコンをUSBデバイス化する  
用意したマイコンをSwitchのコントローラとして認識させます  
別途記事を用意していますのでこちらを参考に進めてください  
→ [マイコンをUSBデバイスとして設定する](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%83%9E%E3%82%A4%E3%82%B3%E3%83%B3%E3%82%92USB%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%A8%E3%81%97%E3%81%A6%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)  
<br>

## 5. Poke-Controllerを実行する
※手順1で安定版を取得した方はPoke-Controller/SerialController/Window.exeから実行できます  

Window.pyというファイルを実行することでウィンドウが開きます  

`cd [Poke-Controllerまでのパス]\Poke-Controller\SerialController`  
Poke-Controller/SerialControllerまで移動  

`python Window.py`  
実行. これでウィンドウが開けば問題なしです  

**Windows 10 例**  
![on_windows](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/pokecon_gui_before_release.PNG)

**Ubuntu 18.04 LTS 例**  
![on_ubuntu](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/on_ubuntu.PNG)

<br>

## 6. シリアル通信の設定を行う  
PC側のCOMポート番号の確認をし, Poke-Controller側へ番号を設定する必要があります  
こちらの記事で説明していますので参照して設定を行ってください  
→ [Switchをシリアル通信で動かす](https://github.com/KawaSwitch/Poke-Controller/wiki/PC-%E3%83%9E%E3%82%A4%E3%82%B3%E3%83%B3-Switch%E3%82%92%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1%E3%81%A7%E5%8B%95%E3%81%8B%E3%81%99)  

コマンドの実行やキーボードでのコントローラ操作で動作確認をしてください  
これらを含めた機能の概要は下記の「各種機能」にて説明しています  
<br>

# 使用上で困ったら
いくつか代表的なQ&Aは[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/Q&A)  
[解決済みIssue](https://github.com/KawaSwitch/Poke-Controller/issues?q=is%3Aissue+is%3Aclosed)も参考にしてみてください  
それでも分からなければ[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)へ投稿してください  
<br>

# 各種機能
備わっている各種機能について簡単に説明します  
画像は適宜追加するかもしれません  

- キャプチャ機能  
  - カメラ指定  
    カメラが接続されている場合, "Camera"欄にキャプチャ映像が映し出されます  
    実行後にカメラを変更する場合は隣の"Reload Cam"ボタンを押してください  

    WindowsOSではカメラ名, それ以外のOSではカメラIDを直接指定します  
    ただしWindowsでも一部環境でカメラ名を指定できないことがあります([Issue #7](https://github.com/KawaSwitch/Poke-Controller/issues/7))  

  - キャプチャ映像の表示/停止  
    "Show Realtime"のチェックボックスのオン/オフで操作  
    オフでも画像認識は使用できます  

  - 画面の静止画キャプチャ機能  
    現在表示しているフレームのキャプチャを撮影しPoke-Controllerディレクトリ化に保存します  
    内部の画像認識で用いる解像度(1280×720)と同じ解像度で保存します  

  - FPS変更  
    表示されているキャプチャ映像の滑らかさを指定できます  
    現在は15, 30, 45(fps)から選択可能です  

  - スクリーン座標の表示  
    キャプチャ映像上でマウスの左ボタンを押下すると押下位置の座標がログに表示されます  
    showは表示解像度での座標, captureはキャプチャ画像/画像認識での解像度です  

- シリアル通信設定  
  - COMポート設定  
    通信に使用するCOMポート番号を設定する場所です  
    変更後は隣の"Reload Port"ボタンを押してください  
    COMポート番号の確認は[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/PC-%E3%83%9E%E3%82%A4%E3%82%B3%E3%83%B3-Switch%E3%82%92%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1%E3%81%A7%E5%8B%95%E3%81%8B%E3%81%99)  

  - シリアル通信の内容の表示の有無  
    "Show Serial"のチェックボックスのオン/オフで操作  
    オンにするとマイコンに送ったシリアル通信の内容をログに表示します  
    具体的な中身は[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%B8%AD%E8%BA%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)で解説しています  

- 設定値の保存  
  Poke-Controlelrの正常終了時に次の設定値が保存され, 次回起動時に自動で設定されます  
    - Camera ID  
    - FPS  
    - COM Port番号（正常に接続できた場合）  
    - Show Realtime / Show Serial / Use Keyboard のチェック状態  

  現在は以上の設定値のみ  

- コントローラ機能  
  - キーボードのコントローラ化  
    "Use Keyboard"チェックボックスのオン/オフで切り替え  
    オンの時には[Readme.md](https://github.com/KawaSwitch/Poke-Controller/blob/master/README.md)の"コントローラ"欄に記述したキーバインドでのSwitchの操作が可能  

  - コントローラGUIの表示  
  "Controller"ボタン押下でコントローラ画面が開き, ボタン操作でSwitchの操作ができます  
  現在はGUIでのスティック入力の長押しには対応していません  

- コマンド実行機能  
  あらかじめ用意されたコマンドor自分で追加したコマンドを選択して実行できます  

  - MCU実行  
    MCU用に書かれたコマンドを実行  
    "Start"ボタンを押した後はシリアル通信なしでも動きます  
    ver1.0では一応追加はできますが非推奨で, 後のバージョンでこの辺りを整えていくつもりです  

  - Python実行  
    Pythonでシリアル通信用に書かれたコマンドを実行  
    デフォルトのコマンドの概要は[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89(%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1-Python))  
    コマンドの追加方法などは[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/%E6%96%B0%E3%81%97%E3%81%84Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)に記載しています  

  - Utility実行  
    少し操作を楽にする程度のコマンドを置いています  
    デフォルトではコントローラ画面用のコントローラ接続/解除が実行できます  

  - コマンドのReload  
    ReloadボタンでPoke-Controllerを終了することなくコードの変更を適用できます  
    コマンド作成時の調整などに便利な機能です([PR #11](https://github.com/KawaSwitch/Poke-Controller/pull/11))  

- ログ表示  
  押下判定のあったボタン/コマンド内でprintされた内容を表示します  
  
<br>

追加や変更があった場合はこちらも編集しますのでご了承ください  
疑問点や記載の仕様と異なる点, また追加/変更要望などあればお気軽に[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)までお願いします  
