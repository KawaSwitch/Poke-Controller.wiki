現在扱えるPythonコマンド用のメソッド/クラスのリファレンス的なものです  
追加要望や変更要望, 質問等あれば[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)へお願いします  

実際のコマンドの追加場所などの説明は[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/%E6%96%B0%E3%81%97%E3%81%84Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)    
また, 書く際はVisual Studio CodeなどPythonの補完が利くエディタを使うことをお勧めします  
<br>  

# 通常メソッド
## press  
btn: 押下するボタン  
duration: 押下時間[秒] デフォルトは0.1  
wait: 押下後に待つ時間[秒] デフォルトは0.1  

使用可能ボタン一覧  
`ボタン: A, B, X, Y, L, R, ZL, ZR, MINUS, PLUS, LCLICK, RCLICK, HOME, CAPTURE`  
`方向: UP, RIGHT, DOWN, LEFT`  

同時押しの際はリスト形式で入力  
3つ以上方向を連ねて書いた場合は後に書いたものが優先されます  
<br>  

**ボタン押下 使用例**  
`self.press(Button.A, 0.1, 0.5)`  
Aボタンを0.1秒間押し, その後0.5秒間何もしない  

`self.press([Button.A, Button.ZR], 1, 0.5)`  
AボタンとZRボタンを1秒間押し, その後0.5秒間何もしない  
<br>  
  

**方向ボタン押下 使用例**  
`self.press(Button.UP, 5, 0.1)`  
左スティックを上方向に5秒間倒し, その後0.1秒間何もしない  

`self.press([Button.RIGHT, Button.UP], 3, 1)`  
左スティックを右上方向に3秒間倒し, その後1秒間何もしない  
<br>  

**ボタンと方向ボタンの同時押下 使用例**  
`self.press([Button.A, Button.LEFT, Button.UP], 0.1, 2)`  
左スティックを左上方向に倒しながらAボタンを0.1秒間押し, その後2秒間何もしない  
<br>

duration, waitの時間は片方, もしくは両方とも設定せずにデフォルト値を使うことできます  
**デフォルト値 使用例**  
`self.press(Button.A, wait=2)`  
Aボタンを0.1秒間(durationのデフォルト値)押し, その後2秒間何もしない  

`self.press(Button.B)`  
Aボタンを0.1秒間(durationのデフォルト値)押し, その後0.1秒間(waitのデフォルト値)何もしない  
<br>  


## wait  
wait_time: 待つ時間[秒]  

**使用例**  
`self.wait(3)`  
3秒間何もしない  
<br>  

## hold, holdEnd
btn: 押下するボタン  

使用可能ボタン一覧は上の関数と同じ  
指定のボタンをholdメソッド実行からholdEndメソッド実行まで押し続けます  
ボタンを押しっぱなし/方向キーを倒しっぱなしにしながら他のボタンを押下したいときに使います  

**使用例**  
`self.hold(Button.UP)`  
`self.wait(1)`  
`self.press(Button.A)`  
`self.wait(1)`  
`self.holdEnd(Button.UP)`  
上方向に倒しっぱなしにして1秒後にAボタンを押下し, その1秒後に上方向の入力を終わる  

`self.hold([Button.UP, Button.RIGHT])`  
`while True:` # pythonの繰り返し構文  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.A, wait=1)`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.R, wait=1)`  
右上方向に倒しっぱなしにして1秒ごとにAボタンとRボタンを交互に押下する  
<br>  


# 画像認識系統
まだ

<br>  


# ユーティリティ
## timeLeap
is_go_back: 時を渡ったあと時間を戻す デフォルトはTrue  
&nbsp;&nbsp;True: 時渡りで時間を戻す  
&nbsp;&nbsp;False: 時渡りで日にちを上げる  
この関数を使うにはPythonCommandを継承したRankGlitchPythonCommandを継承  

時渡りを行うための流れを関数化したものです  

**使用例**  
`self.timeLoop()`  

<br>  


# 繰り返し機構/チェックポイント
現在の実装ではコマンド実行中にストップを押してもシリアル通信や非同期処理のためにすぐには停止できない  
コマンドを停止するには専用の関数をチェックポイントとして置く  
この仕様は後のバージョンでは廃止するかもしれないが, 画像比較チェックポイントの導入に際して役割は残す予定

## finish
繰り返しのないコマンドの一番最後に実行し安全に終了する  
既存の同期(Sync)/非同期(Unsync)コマンドがこのメソッドを使用する代表例  
<br>  

## checkIfAlive
外部からストップ要求が行われたかどうかを判定し, 行われていれば安全に終了する  
基本は繰り返しの中で一回, 長ければチェックを増やすことを推奨します  
<br>  

**使用例**  
`while self.checkIfAlive():`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.A, wait=1)`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.A, wait=1)`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.B, wait=1)`  
1秒ごとにA, A, Bを押下した後, ストップ要求が無ければ繰り返し, 要求があれば終了する  

`while self.checkIfAlive():`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.A, wait=1)`  
&nbsp;&nbsp;&nbsp;&nbsp;`if not self.checkIfAlive(): return`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.A, wait=2)`  
&nbsp;&nbsp;&nbsp;&nbsp;`if not self.checkIfAlive(): return`  
&nbsp;&nbsp;&nbsp;&nbsp;`self.press(Button.B, wait=3)`  
A押下し1秒後ストップ要求の確認, A押下し2秒後ストップ要求の確認...   
このように1行ずつ確認を行うと即座に終了できるが, その分見にくくなるのと動作の重さに繋がってしまう  
この煩わしさの解消(ストップ要求の監視機能)はいずれ対応予定です  

<br>  


# 作ってみよう
実際に作ってみる → [Pythonコマンドの作成手順](https://github.com/KawaSwitch/Poke-Controller/wiki/%E6%96%B0%E3%81%97%E3%81%84Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)      