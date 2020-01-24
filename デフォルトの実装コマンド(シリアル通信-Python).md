デフォルトで使用できるシリアル通信用コマンドを掲載しています  
ここに掲載しているコマンドはすべて動作確認済みです  

不具合や誤動作など何か問題があればお気軽に[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)までご連絡お願いいたします  
また作成したコマンドを[プルリクエスト](https://github.com/KawaSwitch/Poke-Controller/pulls)してくださるのは大歓迎です  

# 執筆途中...


# 現在のReadmeから移植
整理して書き直します

-------------
- Python  
  <画像認識なし/任意>  
  - A連打  
    MCU版と同じ  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/mash_a.PNG" width="720">
    
  - リーグ自動周回  
    MCU版と同じ  
    [発案元](http://niwaka-syndrome.blog.jp/archives/20509394.html) を要参照  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/auto_league.PNG" width="720">
  
  - ワット自動化 高速化版(ランクマッチバグ使用)  
    無限ワット対象の巣の200W/2000Wの光は消しておく.   
    レイドのある巣を選ぶ場合倒しておくかレイドの無い巣を選ぶ.  
    ランクマッチに一戦潜る(シングルorダブル)  
    Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  
    
    1: 「ねがいのかたまり」を巣に投げてレポート書いた後, 話しかけずに待機  
    2: Startを押す  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/inifinity_watt_automation.PNG" width="720">

  - IDくじ自動化(ランクマッチバグ使用)  
    ランクマッチに一戦潜る(シングルorダブル)  
    Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  
    
    1: ポケモンセンターの機械(ロトミ)の話しかける位置に立つ  
    2: Startを押す  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/auto_idLottery.PNG" width="720">
    
  - きのみ自動化(ランクマッチバグ使用)  
    ランクマッチに一戦潜る(シングルorダブル)  
    Switch側の本体設定で「インターネットで時間を合わせる」を**OFF**にしておく.  
    自転車からは降りておく  
    
    <画像認識なし>  
    野生のポケモンが降ってこない1回目だけ取得して終了し時渡り  
    <画像認識あり> Experimental  
    画像認識を用いてゆれが強くなったら終了し時渡り  
    晴れなどの差分画像の変化が生じにくい天候に調整しておく(日付変更等)  
    画面上半分に変化が生じにくい方向を向いておく  
    
    1: きのみを収穫したい木の話しかける位置に立つ  
    2: Startを押す  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/infinity_berry_image_recog.PNG" width="720">  
    
  - シュートシティ カフェ自動化(ランクマッチバグ使用)  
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
    3: Startを押す  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/infinity_cafe_v0.PNG" width="720">
  
  - 自動リリース  
    <画像認識なし>  
    1ボックスすべてのポケモンを逃がします. 空きは不可  
    <画像認識あり>  
    空いている箇所(空白or卵)があればスキップする  
    色違いであればスキップする(後実装で選択式に変更予定)  
    
	プラスボタンで技構成のあるステータス画面を表示するようにしておく      
    ボックス内の持ち方を「つうじょう」にする(デフォルトの赤い矢印の状態)  
    
    1: ボックスを開き一番左上のポケモンにカーソルを合わせる  
    2: Startを押す  
    <img src="https://github.com/KawaSwitch/Poke-Controller/blob/photo/photos/Wiki/Commands/auto_release.PNG" width="720">  
  
  <br>
  
  <画像認識必須>  
  現在なし  

  <br>