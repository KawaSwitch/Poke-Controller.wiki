PCからマイコンを経由してSwitchを動かすためのシリアル通信を行います  
はんだ付けは一切行いません  

## 下準備  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki)で必要なものをそろえる  
[ここ]()でマイコンをUSBデバイスとして認識させる

## 繋ぎ方
次の画像のようにジャンパワイヤを使ってArduinoとシリアル変換アダプタを繋げる  
自分が購入したシリアル変換アダプタは電源を5Vと3.3Vで選べるようですが初期が5Vですので何もいじらなくてOKです  

![シリアル変換アダプタ 接続状況](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/arduino_serial_connection.JPG)

**ジャンパワイヤの接続**  
自分の購入したものだとすべてメス-メス  
[画像中のジャンパワイヤの色] Arduino側-ジャンパワイヤ側  
[赤]5V - VCC  
[黒]GND - GND  
[橙]TX→1 - TX  
[黄]RX←0 - RX (今回は必要ないが一応)  

ちなみに白いジャンパワイヤはdfuモードに入るためのものなので今回は関係ないです  

## COM番号の確認
Windows系でシリアル通信を行う際にはCOM番号という識別番号が必要です  
環境によってばらばらなので次の手順で確認しましょう  

1. USBシリアル変換アダプタを繋げた状態のArduinoをPCと接続  
自分の環境で言えばPC-(USB A-microBケーブル)-シリアル変換アダプタ-Arduino  
2. デバイスマネージャーを開く  
左下のここを入力して検索に"デバイスマネージャー"と打つと出てきます  
3. "ポート(COMとLPT)"欄をクリックし展開する  
4. "USB Serial Port"のCOM番号を確認する  

次の画像は自分の環境でのCOM番号です  
この場合は"3"となります  

![COM番号確認](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/com_number_detect.PNG)

## Poke-ControllerのCOM Portへ設定する
先ほど確認したCOM番号を実行したウィンドウ内の"COM Port"欄に入力します  
入力を終えたらすぐ右側の"Reload Port"ボタンを押してください

COM番号が違う場合やそもそも接続していない場合に実行した際は,  
次の画像のようにログに"COM Port: can't be established"のようなメッセージが出ます

![not_connected](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/com_disconnected.PNG)

この作業を毎回行いたくない場合は  
Poke-Controller/Window.py  
の最初らへんにある  
DEFAULT_COM_PORT = 3  
の3の部分を自分が調べた番号へ変更してください  