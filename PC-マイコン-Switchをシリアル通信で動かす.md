PCからマイコンを経由してSwitchを動かすためのシリアル通信を行います  
はんだ付けは一切行いません  

## 下準備  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki)で必要なものをそろえる  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%83%9E%E3%82%A4%E3%82%B3%E3%83%B3%E3%82%92USB%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%A8%E3%81%97%E3%81%A6%E8%AA%8D%E8%AD%98%E3%81%95%E3%81%9BSwitch%E3%82%92%E6%93%8D%E4%BD%9C%E3%81%99%E3%82%8B)でマイコンをUSBデバイスとして認識させる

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

COM番号が設定され"COM Port [number] connected successfully"と出ればOKです  
この値は設定が成功された後, Exitボタンもしくはウィンドウのバツボタンで閉じた際に記憶されます  

<br>  

COM番号が違う場合やそもそも接続していない場合に実行した際は,  
次の画像のようにログに"COM Port: can't be established"のようなメッセージが出ます  

![](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/com_disconnected.PNG)

<br>  

不明な点があればお気軽に [Issue](https://github.com/KawaSwitch/Poke-Controller/issues) まで