デフォルトで使用できるシリアル通信用コマンドを掲載しています  
ここに掲載しているコマンドはすべて動作確認済みです  

不具合や誤動作など何か問題があればお気軽に[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)までご連絡お願いいたします  
また作成したコマンドを[プルリクエスト](https://github.com/KawaSwitch/Poke-Controller/pulls)してくださるのは大歓迎です  

**<注意事項>**  
**初回のマイコン差し込み時は何かボタンを押すなどしてコントローラ認識を行ってください**  
<br>

# 雛形
## コマンド名
コマンドの簡単な説明と代表的な画像を1枚  
プルリクエストであれば製作者とプルリク番号を併記  

### オプション
現在未実装 ver1.0以降  
例: 繰り返し回数, 終了条件  

### 前準備
コマンドを実行する前に必要な動作  

### 動作
コマンドで行う具体的な動作と詳細な使い方  
<br>

# 画像認識なし/任意 コマンド
キャプチャボードなし: 画像認識なしで実行  
キャプチャボードあり: 画像認識ありのコードとして実行  
画像認識へ移行するかどうかはコマンドの実装によって異なります  
<br>

<details>
<summary>A連打</summary>

### A連打
Aボタンを等間隔で押下します  
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/mash_a.PNG" width="720">

### 前準備
特になし

### 動作
Aボタンを連打します  
主に穴掘り兄弟での使用を想定  
</details>
<br>


<details>
<summary>リーグ自動周回</summary>

## リーグ自動周回
リーグを画像認識なしで周回します  
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/auto_league.PNG" width="720">

### 前準備
- 手持ちにザシアン1体のみを加える
  - くちたけん を持たせる
  - 技をアイアンヘッドのみ

周回効率をあげるならば
  - 攻撃上方補正の性格/ミント使用(推奨:いじっぱり)
  - 攻撃に努力値を最大の252振る
  - アイアンヘッドのPPを増やしておく

リーグトーナメントの受付に話しかけれる状態にしておく  

### 動作
Aを数回連打した後にBを押下します  
ザシアンがいない場合やより詳しい説明は[発案元](http://niwaka-syndrome.blog.jp/archives/20509394.html)を参考にしてください  
</details>
<br>


<details>
<summary>自動逃がし/自動リリース</summary>

### 自動リリース
1ボックス全てのポケモンを逃がします  
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/auto_release.PNG" width="720">

### 前準備
プラスボタンで技構成のあるステータス画面を表示するようにしておく      
ボックス内の持ち方を「つうじょう」にする(デフォルトの赤い矢印の状態)  
    
ボックスを開き一番左上のポケモンにカーソルを合わせる  

### 動作
<画像認識なし>  
1ボックスすべてのポケモンを逃がします. 空きは不可  

<画像認識あり>  
空いている箇所(空白or卵)があればスキップする  
色違いであればスキップする(後実装で選択式に変更予定)  

</details>
<br>


<details>
<summary>（ランクマッチバグ使用）無限ワット取得 自動化</summary>

### 無限ワット(ランクマ)
ランクマッチバグを使用してワットを自動で取得します    
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/inifinity_watt_automation.PNG" width="720">

### 前準備
ランクマッチに一戦潜る(シングルorダブル)  
Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  
無限ワット対象の巣の200W/2000Wの光は消しておく.   
レイドのある巣を選ぶ場合倒しておくかレイドの無い巣を選ぶ.  

「ねがいのかたまり」を巣に投げてレポート書いた後, スタート  

### 動作
2000Wを取得→時渡り→ワット復活→2000Wを取得...の繰り返し  

</details>
<br>


<details>
<summary>（ランクマッチバグ使用）無限IDくじ 自動化</summary>

### 無限IDくじ(ランクマ)
ランクマッチバグを使用してポケモンセンターのロトミのIDくじ引きを無限に行います  
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/auto_idLottery.PNG" width="720">

### 前準備
ランクマッチに一戦潜る(シングルorダブル)  
Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  
    
ポケモンセンターの機械(ロトミ)の話しかける位置に立つ  

### 動作
IDくじ引く→時渡り→IDくじ引く...の繰り返し  

</details>
<br>


<details>
<summary>（ランクマッチバグ使用）無限きのみ取得 自動化</summary>

### 無限きのみ(ランクマ)
ランクマッチバグを使用してきのみを取得し続けます  
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/infinity_berry_image_recog.PNG" width="720">

### 前準備
ランクマッチに一戦潜る(シングルorダブル)  
Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  

自転車からは降りておく  
きのみを収穫したい木の話しかける位置に立つ  

### 動作
<画像認識なし>  
野生のポケモンが降ってこない1回目だけ取得して終了し時渡り  

<画像認識あり> Experimental  
画像認識を用いてゆれが強くなったら終了し時渡り  
晴れなどの差分画像の変化が生じにくい天候に調整しておく(日付変更等)  
画面上半分に変化が生じにくい方向を向いておく  

</details>
<br>


<details>
<summary>（ランクマッチバグ使用）シュートシティカフェ 自動化</summary>

### 無限カフェ(ランクマ)
ランクマッチバグを使用してカフェバトルの自動化を行います  
<img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/infinity_cafe_v0.PNG" width="720">

### 前準備
ランクマッチに一戦潜る(シングルorダブル)  
Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  
Xメニューのタウンマップを左上に移動させてカーソルを合わせておく(Yボタンで入れ替え可能)  
戦闘アニメーションを**OFF**にしておく  
PPを回復しておく  
    
**必要なポケモン**  
マジカルシャインを覚えさせたブリムオン100レベルCS極振り  
マジカルシャインを技構成の一番上にしておく  
    
ブリムオンよりSが低く戦闘開始時に特性が表示されないポケモン(レベルUP演出省略のため100レベル推奨)  
私はレイド用のHA極振りのニャイキングを使ってます  
    
1: 上記ポケモンをブリムオン先頭にして2匹だけいれておく(戦うには2匹以上必要)  
2: シュートシティのカフェで話しかける位置に立つ  

### 動作
マジカルシャインのデフォルトPPである10回の対戦を行う.  
その後ポケモンセンターへ回復しに行き, 再び対戦...の繰り返し  

</details>
<br>
