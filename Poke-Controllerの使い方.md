Poke-Controllerを動かすまでの準備と各種機能について説明します  
不明点があればお気軽に[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)まで  
<br>

# 準備
## 1. Poke-Controllerをダウンロードする  
以下のいずれかの方法で行えます  

**<直接ダウンロード>**  

- 最新版  
[ホーム](https://github.com/KawaSwitch/Poke-Controller)から以下のように取得  
![Home](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/github_home_marked.PNG)  
![Download ZIP](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/github_home_zip_download_marked.png)  

- 安定版  
[リリースページ](https://github.com/KawaSwitch/Poke-Controller/releases)から  
2020/1/22現在は正式なリリースは無くPreRelease版しかありませんので最新版の取得をおすすめします  

**<git使用>**  

gitのcloneコマンドを用いてクローンする  
`git clone https://github.com/KawaSwitch/Poke-Controller.git`  

更新の取得  
`git pull origin master`  

現在はmasterブランチを主軸に開発していますが, のちにdevelopブランチに移行予定  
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
一番左の(base)が([name])となっているはずです  
<br>

## 3. 実行に必要なパッケージをインストールしていく  
Anaconda Promptを開いたまま次のように実行しすべてインストールする  
（[Y/n]のように聞かれたらYを入力してエンターか, そのままエンターを押す）  

`pip install opencv-python` (OpenCV)  
`pip install pynput` (pynput)  
`conda install pyserial` (pyserial)  
`conda install Pillow` (PIL)  
`conda install -c pythonnet pythonnet` (pythonnet)  
<br>

## 4. Poke-Controllerを実行する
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

# 各種機能
