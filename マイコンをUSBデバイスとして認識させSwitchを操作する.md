[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki)の環境での説明を行います  
OSや機材が違う方は適宜読み替えてください  
私が答えれる範囲であればIssueへ投稿してくだされば回答します  

**別環境  例**  
MAC OS: [macOSでArduino UNO R3にDFUモードでプログラムを書き込む(酢ろぐ！ 様)](https://blog.ch3cooh.jp/entry/arduino/flash_to_atmega16u2)  
(最終アクセス: 2019/12/19)  
<br>  

## 初めに: DFUモードに入るの怖い
ArduinoにUSBデバイスとしての機能を持たせるためにはファームウェアの書き換えが必要です  
その過程でDFUモードに入る時に"ショート"という作業を行いますが火花などは飛び散りません  
"短絡"と同じ意味ですがこちらの方が安心される方もいるかもしれません  
(自分は電子系の人間ではないので安心します)  

次のようにジャンパワイヤ(メス-メス)を下のようにUSBと一番近い2ピンに接続するだけです  
PCと接続後, 2秒ほどでオレンジの点滅が確認できたら片方/もしくは両方を外します  

![DFUモード_ジャンパワイヤ](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/dfu_mode.JPG)

<br>  

## 手順
時間がある時に追記します