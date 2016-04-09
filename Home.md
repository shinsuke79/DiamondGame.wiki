# DiamondGameについて
![](wiki/diamond_1closeup.png)  
DiamondGameはボードゲーム「ダイアモンドゲーム」のシミュレータです。  
自分でAIを作って自分のAIと対戦したり、他のAIと対戦させることができます。  
現在はコンソール上で動作確認ができており、#32にてJavaFXのUIを実装中です。

## 目次
* ダウンロード
* [ルールについて](#%E3%83%AB%E3%83%BC%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
* 遊び方(コンソール)
* 遊び方(JavaFX)
* AIの作り方

## ダウンロード
### コンソール版
**実行ファイル**  
[DiamondGameOnConsole.jar(120KB)](https://github.com/yone6379/DiamondGame/blob/master/DiamondGame/DiamondGameOnConsole.jar?raw=true)

**必要環境**  
* [JRE](https://java.com/ja/download/)がインストールされていること
* PATHにJre/binが追加されていること([参考:JavaDrive](http://www.javadrive.jp/install/jdk/index4.html))

## ルールについて
一般的なルールと異なる箇所もあるので注意してください。  
![ルール概要](wiki/slide1.PNG)  
チームは赤・黄・緑の３チームです。最初に駒を動かすチームはゲーム開始時にランダムに決まります。  
ゲームは赤→緑→黄の順で進みます。  
ユーザーが考える時間には１ターンごと制限時間があります。制限時間はゲーム開始時に決定します。  

## 遊び方
