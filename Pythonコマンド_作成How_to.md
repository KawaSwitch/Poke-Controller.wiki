現在扱えるPythonコマンド用のメソッド/クラスのリファレンス的なものです  
追加要望や変更要望, 質問等あればIssueへお願いします  

実際のコマンドの追加場所などの説明は[こちら](https://github.com/KawaSwitch/Poke-Controller/wiki/%E6%96%B0%E3%81%97%E3%81%84Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)    
また, 書く際はVisual Studio CodeなどPythonの補完が利くエディタを使うことをお勧めします  

# 通常メソッド
## pressButton  
btn: 押下するボタン string型  
duration: 押下時間[秒]  
wait_time: 押下後に待つ時間[秒]  

使用可能ボタン一覧(大文字/小文字区別なし)  
A, B, X, Y, L, R, ZL, ZR, MINUS, PLUS, LCLICK, RCLICK, HOME, CAP  
同時押しの際はスペースを空けて入力  

**使用例**  
`self.pressButton('A', 0.1, 0.5)`  
Aボタンを0.1秒間押し, その後0.5秒間何もしない  

`self.pressButton('A ZR', 1, 0.5)`  
AボタンとZRボタンを1秒間押し, その後0.5秒間何もしない  
<br>  
  
## pressDirection  
dir: 押下する方向ボタン string型  
duration: 押下時間[秒]  
wait_time: 押下後に待つ時間[秒]  

使用可能フォーマット(大文字/小文字区別なし)  
'L|R' 'LEFT|RIGHT|UP|DOWN' 'LEFT|RIGHT|UP|DOWN'  
3つ以上方向を連ねて書いた場合は後に書いたものが優先されます  

**使用例**  
`self.pressDirection('L UP', 5, 0.1)`  
左スティックを上方向に5秒間倒し, その後0.1秒間何もしない  

`self.pressDirection('R UP RIGHT', 3, 1)`  
右スティックを右上方向に3秒間倒し, その後1秒間何もしない  
<br>  

## pressButtonWithDirection  
btn: 押下するボタン string型  
dir: 押下する方向ボタン string型  
duration: 押下時間[秒]  
wait_time: 押下後に待つ時間[秒]  

使用可能ボタン一覧・使用可能フォーマットは上2つの関数と同じ  

**使用例**  
`self.pressButtonWithDirection('A', 'L UP', 0.1, 0.1)`  
左スティックを上方向に倒しながらAボタンを0.1秒間押下し, その後0.1秒間何もしない  

`self.pressButtonWithDirection('B ZR', 'R UP RIGHT', 3, 1)`  
右スティックを右上方向に倒しながらBボタンとZRボタンを3秒間押下し, その後1秒間何もしない  
<br>  


## wait  
wait_time: 待つ時間[秒]  

**使用例**  
`self.wait(3)`  
3秒間何もしない  
<br>  

# 画像認識系統
まだ

<br>  
<br>  




