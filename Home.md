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
マスの移動は1マス移動かまたいで連続移動のどちらかです。2つを組み合わせることはできません。

## 遊び方(コンソール版)
### 手順
1. ダウンロードからDiamondGameOnConsole.jarをダウンロードします
2. ダウンロードしたフォルダでコンソールを開きます（WindowsならShift＋右クリック -> コマンドウィンドウをここで開く）
3. java -jar DiamondGameOnConsole.jar とコンソールに入力し、ゲームを起動します
4. ゲームの設定を聞かれるので、指示に従って入力してください
5. ゲーム開始: と表示されたら1を入力することでゲームが始まります

### 実行の例
    C:\Users\0000140105\Desktop>java -jar DiamondGameOnConsole.jar
    1:ゲーム開始
    >1
    ゲーム開始
    赤チームのユーザーを選択してください
    0:山登りCOM     1:優柔不断COM   2:よね  3:無口COM       4:おばかCOM     5:プレイヤー
    >0
    緑チームのユーザーを選択してください
    0:山登りCOM     1:優柔不断COM   2:よね  3:無口COM       4:おばかCOM     5:プレイヤー
    >1
    ?チームのユーザーを選択してください
    0:山登りCOM     1:優柔不断COM   2:よね  3:無口COM       4:おばかCOM     5:プレイヤー
    >5
    １ターンあたりの制限時間を秒単位で入力してください(最低1秒)
    >100
    1:このゲーム結果を記録に残す 2:このゲーム結果を記録に残さない
    >1
    1:ゲーム開始
    >1