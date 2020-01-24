PCからマイコンを経由してSwitchを動かすためのシリアル通信を行います  
はんだ付けは一切行いません  

## 下準備  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki)で必要なものをそろえる  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/Poke-Controller%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)でPoke-Controllerを導入しておく  

## 繋ぎ方
次の画像のようにジャンパワイヤを使ってArduinoとシリアル変換アダプタを繋げる  
自分が購入したシリアル変換アダプタは電源を5Vと3.3Vで選べるようですが初期が5Vですので何もいじらなくてOKです  

![シリアル変換アダプタ 接続状況](https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/arduino_serial_connection.JPG)

**ジャンパワイヤの接続**  
[青]GND - GND  
[紫]TX→1 - TX  

以下は必要ありません  
5V - VCC  (USBから給電されるので要らない)  
RX←0 - RX (Switch → PCは通信しないので要らない)  

ちなみに白いジャンパワイヤはdfuモードに入るためのものなので今回は関係ないです  

## COM番号の確認
Windows系でシリアル通信を行う際にはCOM番号という識別番号が必要です  
次の手順で確認しましょう  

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