# Unityと連携する
* UnipadとUnityをOSCにて接続します。
* UnityアプリのゲームパッドとしてUnipadを利用するチュートリアルです。
* Unipadが動作している端末はUnityを実行するPCと**同一のWifiネットワーク環境に接続している必要があります。**
* Unity 5.2.4　および 5.3.1で動作確認をしています。

### 1. 新規のプロジェクトを作成する

### 2. [Unity用のパッケージ](/download/unity-package-latestdownload.php)をダウンロードしてAssetsフォルダ内に配置する
* ProjectビューのAssetsフォルダ上でメニュー表示 > Import Package > Custom Packeage　でダウンロードしたUnipad.unitypackageを選択してください。  
<img src="https://github.com/the6th/Unipad/wiki/images/tut-unity5.png" width="400" />

* 以下のようなフォルダ構成になるはずです。  
<img src="https://github.com/the6th/Unipad/wiki/images/tut-unity4.png" width="400" />
### 3.sample.sceneを開く
* Unipadフォルダ内のsample.sceneを開いて実行してください。  
<img src="https://github.com/the6th/Unipad/wiki/images/tut-unity4.png" width="400" />
* Sceneビューに以下のような画面が表示されるはずです。  
<img src="https://github.com/the6th/Unipad/wiki/images/tut-unity1.png" width="400" />


### 4.Unipadを起動して、「新しい接続」から以下の内容を指定して、接続を行ってください。
|項目|入力内容|
|--|--|
|Name | ※任意の名前  履歴画面で表示されます|
|Host | Unityが動作しているPCのIPアドレス。 Sceneビューの右上にも表示されています。**|
|Port | 6666 |
|Prtcl| OSC|

### 5.動作確認
* 接続が正常に行われると、UnipadのPadtypeが自動的にGamePadに切り替わります。
* 十字キーとAボタンで魚の操作ができます。
* サンプルでは最大3台のUnipadで3匹の魚が操作できます。
* 接続先ポートと、デフォルトのPadtypeは　OSCHostControllerのスクリプトにて設定されています。  
<img src="https://github.com/the6th/Unipad/wiki/images/tut-unity2.png" width="500" />

* Sceneビュー上のGUIボタンを押すと、UnipadのPadTypeを変更することができます。







