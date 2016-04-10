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
マスの移動はA:自由に1マス移動か、B:またいで連続移動のどちらかです。2つを組み合わせることはできません。

## 遊び方(コンソール版)
### 手順
1. ダウンロードからDiamondGameOnConsole.jarをダウンロードします
2. ダウンロードしたフォルダでコンソールを開きます（WindowsならShift＋右クリック -> コマンドウィンドウをここで開く）
3. `java -jar DiamondGameOnConsole.jar`とコンソールに入力し、ゲームを起動します
4. ゲームの設定を聞かれるので、指示に従って入力してください
5. ゲーム開始: と表示されたら1を入力することでゲームが始まります

### 実行の例
    C:\Users\XXXX\Desktop>java -jar DiamondGameOnConsole.jar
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
「プレイヤー」を選択すると自分で駒を動かせます。自分のターンが回ってきた時に移動する駒を聞かれます。  
すでに移動できる駒とその移動先が計算されているので、その中から選んでください。  
### ユーザーの説明(2016/04/10時点)
* 山登りCOM : 「山登り法」を使用したUserです。今のターンのみで最適な手を打ってきます。
* 優柔不断COM : 「幅優先探索」を使用したUserです。現在と次のターンを考えて最適な手を打ってきます。
* よね : 優柔不断COMを改良したUserです。若干高速化することで3ターン先まで先読みし、最適な手を打ってきます。
* 無口COM : 練習用。自分のターンになっても駒を動かしません。ゴールの邪魔になる駒だけ最初に動かします。
* おばかCOM : 練習用。自分が動かせる駒からランダムに次の一手を決めます。ゴールするつもりがありません。
* プレイヤー : このUserを選択すると自分で駒を動かせます

## AIの作り方
詳細はソフトウェアリファレンスを参照してください。
本当にシンプルなAIを以下に示します。  

	public class SampleUser extends User {
	
		public SampleUser(UserInfo userInfo) {
			super(userInfo);
		}
	
		@Override
		protected void think(UserBoard userBoard, Move moveResult) {
			// 移動先がある駒一覧を取得
			UserPiece[] pieces = (UserPiece[])userBoard.getMovableUserPieces(getMyTeam()).toArray();
			// 移動する駒をランダムに決定
			UserPiece targetPiece = pieces[new Random().nextInt(pieces.length)];
			moveResult.mPiece = targetPiece;
	
			// 移動する駒が移動できるマス一覧を取得
			UserCordinate pieceCordinate = userBoard.getUserCordinateFromPiece(targetPiece);
			Set<UserCordinate> movableCordinates = userBoard.getMovableCordinates(pieceCordinate);
	
			// 評価値が最大になる移動先を選択
			Cordinate targetCordinate = movableCordinates.stream().map((UserCordinate u)->{
				// それぞれの移動先でMoveを作成
				Move move = moveResult.cloneMove();
				move.mMoveSpots.add(userBoard.getCordinateFromUserCordinate(pieceCordinate));
				return move;
			})
			.max((Move move1, Move move2)->{
				// それぞれのMoveをUserBoardに適用して評価値を比較
				int point1=0, point2=0;
				userBoard.init();
				userBoard.move(move1);
				point1 = userBoard.getPoint(getMyTeam());
				userBoard.init();
				userBoard.move(move2);
				point2 = userBoard.getPoint(getMyTeam());
				return point1 - point2;
			})
			// 最大となったMoveのCordinateを取得
			.get().mMoveSpots.get(0);
			moveResult.mMoveSpots.add(targetCordinate);
		}
	
		@Override
		public void handShake(User handShakeUser, TeamColor teamColor) {
			// 相手の情報が渡されます
			// NOP
		}
	
		@Override
		public void notifyCancelled() {
			// 制限時間切れになった時にコールされる関数です
			// NOP
		}
	
	}