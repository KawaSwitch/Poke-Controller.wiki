Poke-Controllerを使用する上での代表的なQ&Aをまとめました  
これら以外にも[解決済みIssue](https://github.com/KawaSwitch/Poke-Controller/issues?q=is%3Aissue+is%3Aclosed)を参考にしてください  

それでも解決しない場合はお気軽に[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)までお願いします  
<br>

# Q&A
## 推奨スペックは？
開発PCと動作検証PC(ノートPC)で試した画像処理込みの動作スペック表を記載します  
あくまで参考程度にご確認ください  

| -- | 推奨スペック | 最低保証動作スペック | 
| -- | -- | -- | 
| OS | Windows 10 / Ubuntu 18.04 LTS | Windows 10  ※1 |
| CPU | Intel(R) Core(TM) i7-6700 @3.4GHz 4コア | 〃 i5-6200U @2.3GHz 2コア |
| メモリ | 16GB | 8GB |
| ビデオカード | NVidia Quadro M2000  ※2 | Intel(R) HD Graphics 520 (オンボード) |

またパッケージ等をインストールするためのディスクの空き容量も必要です  

※1 現在, Mac OSでは動作未確認です  
※2 [ベンチマーク](https://gadgedge.com/gpu)によればGeForce GTX 480, 590程度  
<br>

## ソフトウェアでキャプボの映像を取り込んだ時に真っ暗になる  
取り込み解像度が1280×720でないと映らないバグがあります  
[Issue #5](https://github.com/KawaSwitch/Poke-Controller/issues/5)を参照してみてください  
<br>

## マイコン挿入直後の1回目の入力が反映されない  
Switchの仕様で新しいコントローラ接続後の最初の1回目の入力は接続認識のために使われます  
挿入直後はあらかじめコントローラ機能などを使って一度認識をさせておいてください  
<br>

## デフォルトコマンドの使い方が分からない  
- MCUコマンドの場合  
現在のデフォルトMCUコマンドはPythonコマンドと同じなのでそちらを参照  
- Pythonコマンドの場合  
[デフォルトの実装コマンド(シリアル通信)](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89(%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1-Python))を参照  
<br>

## Pythonコマンドの追加の仕方が分からない  
[新しいPythonコマンドの作り方](https://github.com/KawaSwitch/Poke-Controller/wiki/%E6%96%B0%E3%81%97%E3%81%84Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)を参照  
<br>

## 画像認識用の関数が使えない  
ImageProcPythonCommandクラスを継承してください  
<br>

## Captureで取得できる画像の解像度は？
1280(width)\*720(height)です  
内部の画像処理はすべてこの解像度で行われます  
キャプチャ映像の表示解像度は640*360ですが, これは処理速度のために小さくしているだけです  
<br>

## シリアル通信で送信している文字列は？
[シリアルデータの中身について](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%B8%AD%E8%BA%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参照
<br>
