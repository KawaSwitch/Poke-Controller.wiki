本プロジェクトPoke-Controllerはポケモン剣盾のあらゆる操作の自動化を目的としています  
必要なものを準備して早速始めてみましょう  

**Windows 10での準備を示します**  
**他のOSをご使用の方は別途示す参考記事を見ながら進めてください**  
  
  
## 必要なもの  
- ハードウェア  
  - ATMega16U2 / ATMega32U4 Board    
  - USBシリアル変換アダプタ  
  - 変換ケーブル 適宜もってなかったら
  - ジャンパワイヤー 3本（オス-オス 2本, メスーメス1本）  
  - キャプチャボード（画像認識処理による自動化がやりたいなら)  
- ソフトウェア  
  基本的に調べて出てくるもので大丈夫ですが一応自分がDLしたサイトを載せておきます  
  - dfu-programmer  
    [ここ](https://sourceforge.net/projects/dfu-programmer/files/dfu-programmer/0.7.0/)とか 0.7.0以上を推奨  

  以下2つは自分でmakeする場合に必要となります
  - WinAVR  
    [ここ](https://ja.osdn.net/projects/sfnet_winavr/)の2010が入っているのとか  
  - Make for windows  
    [ここ](https://qiita.com/tokikaze0604/items/e13c04192762f8d4ec85)を参考に Windows10でも大丈夫です
<br>

上のハードウェアで自分が購入したものは以下の通りです  

[ELEGOO Arduino Uno R3 (Amazon)](https://www.amazon.co.jp/gp/product/B06Y5TBNQX)  
[Arduino Uno R3 (スイッチサイエンス)](https://www.switch-science.com/catalog/789/)  
上は完コピ製品で安いですが在庫が切れやすいです(A-BのUSBケーブルが付属)  
下はオリジナルで少し高いですが永久保証で無料交換可能なので好きな方を選んでください  
ただしオリジナルはA-BのUSBケーブルがついていないので別途購入してください  

[FTDI USBシリアル変換アダプター Rev.2 (Amazon)](https://www.amazon.co.jp/gp/product/B01LVXGT04)  
[FTDI USBシリアル変換アダプター Rev.2 (スイッチサイエンス)](https://www.switch-science.com/catalog/2782/)  
品切れ起こしてることがあるのでAmazon経由とスイッチサイエンス直接両方のリンクを貼っておきます  

[AtoCのUSB変換アダプタ](https://www.amazon.co.jp/gp/product/B0791YX2D1)  
携帯モードでもやりたいなら  

[A-micro BのUSBケーブル](https://www.amazon.co.jp/gp/product/B01FVDERZE)  
PC-シリアル変換アダプタの接続用ケーブル  
自分の買ったUSBシリアル変換アダプタがUSB micro Bだったのでそれに合わせて買いました  

[WayinTop ブレボ/ジャンパワイヤーキット](https://www.amazon.co.jp/gp/product/B07WYYLS82)  
dfuモードに入るのに1本, マイコンとUSBシリアル変換に2本使います  
ついでにArduino触りたかったのでこれ買いましたがジャンパワイヤがメス-メス/メス-オス/オス-オスで十分な数入ってます  

[I-O DATA USB-HDMI UVCキャプチャボード GV-HUCV](https://www.amazon.co.jp/gp/product/B07CZRHX2V)  
画像認識での自動化がやりたい人はキャプボを用意(お値段結構します)  
UVC対応なので別途ソフトが要らずお手軽に使えます  
ただキャプチャボードの中では安いものなので遅延等気になる方は別のものをお勧めします  
<br>
<br>
以下これらを用いて準備/実行を行います  
分からないことがあったり詰まったりしたら遠慮なく[Issue](https://github.com/KawaSwitch/Poke-Controller/issues)機能を使って質問してください!  

## Poke-Controllerを使ってみる
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/Poke-Controller%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  

## PCからシリアル通信でSwitchを動かす  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/PC-%E3%83%9E%E3%82%A4%E3%82%B3%E3%83%B3-Switch%E3%82%92%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1%E3%81%A7%E5%8B%95%E3%81%8B%E3%81%99)  

## 自分で新しいコマンド(Python)を作成する  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/%E6%96%B0%E3%81%97%E3%81%84Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)  

## コマンド作成How to  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/Python%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89_%E4%BD%9C%E6%88%90How_to)  

## 画像認識処理を用いたコマンドを作成する  
[ここ](https://github.com/KawaSwitch/Poke-Controller/wiki/%E7%94%BB%E5%83%8F%E8%AA%8D%E8%AD%98%E3%81%A8%E3%81%AF)  

## それ以外  
[Pythonのデフォルトコマンドについて](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89(%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1-Python)) ← 準備中  
[シリアルデータの中身について](https://github.com/KawaSwitch/Poke-Controller/wiki/%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%B8%AD%E8%BA%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)  
[リリースについて](https://github.com/KawaSwitch/Poke-Controller/wiki/About-Releases)  
