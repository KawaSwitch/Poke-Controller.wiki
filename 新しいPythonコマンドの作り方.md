Joystick.cにコードを書いて毎回makeして書き込んで...ああ失敗したもう一回書き換えて接続してmakeして書き込んで...  
シリアル通信+python言語を用いてこれをなくすのが目的です  
pythonのコマンド作成について掲載していきます  
分かりにくいと感じた方は是非[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)でご指摘お願いします 

---

<br>

<details>
<summary>ver 1.0-beta 以降</summary>

## 追加場所
- 実際のマクロコードの編集/ウィンドウ上でのコマンド名の編集  
Poke-Controller/SerialController/PythonCommand.py  

## 追加方法
1. PythonCommand.pyのSampleクラスをコピペして別の位置に貼り付ける  
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how1.PNG)  

2. 貼り付けたクラス名を好きな名前に変更し, __init__メソッドの中のSampleも変更した名前にする
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how2.PNG)  
  
3. コマンドを配列に追加する  
   PythonCommand.pyのSampleクラスの下にあるcommandsへ  
   `'表示する名前': 変更した名前`  
   として追加する  
   ![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how3_ver_1_beta.png)  

3'. (確認)ラジオボタンをPythonに切り換え, コンボボックスの中に作成したコードがある  
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_howto5.PNG)  

4. PythonCommand.pyの自分が作成したクラス内のdoメソッド内にコードを書いていく  
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how4.PNG)  
</details>
<br>


<details>
<summary>ver 1.0-alpha</summary>

## 追加場所
- 実際のマクロコードの編集  
Poke-Controller/SerialController/PythonCommand.py  
- ウィンドウ上でのコマンド名の編集  
Poke-Controller/SerialController/Window.py  

## 追加方法
1. PythonCommand.pyのSampleクラスをコピペして別の位置に貼り付ける  
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how1.PNG)  

2. 貼り付けたクラス名を好きな名前に変更し, __init__メソッドの中のSampleも変更した名前にする
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how2.PNG)  
  
3. コマンドを配列に追加する  
   Window.pyのGUIクラスの__init__メソッドの中のself.py_commandsへ  
   `PythonCommand.変更した名前('表示する名前')`  
   として追加する  
   ![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how3.PNG)  

3'. (確認)ラジオボタンをPythonに切り換え, コンボボックスの中に作成したコードがある  
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_howto5.PNG)  

4. PythonCommand.pyの自分が作成したクラス内のdoメソッド内にコードを書いていく  
![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/py_command_how4.PNG)  
</details>
<br>

使える関数はボタン/移動(同時押し対応)や画像認識などです  
関数のリファレンス的なものは[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89_%E4%BD%9C%E6%88%90How_to)に置きます  

またpythonはプログラミング言語なので, 数回の部分的な繰り返しや画像処理の結果から分岐させたりなどもお手の物です  
今現在はコードが少ないですがどんどん更新してリリースしていきます  
作ったコードを[プルリクエスト](https://github.com/KawaSwitch/Poke-Controller/pulls)で送ってもらうのは大歓迎です  
要望があれば[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)などへお願いします  