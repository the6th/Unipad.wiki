
### 送信メッセージ一覧
|path|説明|
|--|--|
|/hello|接続開始メッセージ|
|/bye |接続終了メッセージ|
|/update |アップデート開始（操作可能状態）|
|/touch/start|ボタンタッチ開始|
|/touch/end|ボタンタッチ終了|
|/touch/repeat|ボタンタッチリピート状態|
|/touch/pos|タッチパット座標|
|/touch/pos2|タッチパット2の座標|
|/sensor/accel|加速度センサー値 ACCELで取得(**未対応**) 右手系の座標軸 動きがあった時だけ反応する シェイクジェスチャー向き ローパスフィルターを少しかけています。|
|/sensor/gyroAttitude|ジャイロセンサー値、デバイスの姿勢 **GYROATTITUDE**で取得 机の上に置いた状態で、XYZが0,0,0となる 寝転んだ状態での操作が難しい デバイスの姿勢をクォータニオンで返す|
|/sensor/gyroUnbiased|ジャイロセンサー値、XYZ各軸の回転速度 **GYROPAD**で取得。|
|/sensor/audio|マイクの音量を取得|
|/dialog/clicked/{ID}| /dialog/open で表示されたダイアログの選択内容が通知される。|



# 送信メッセージ詳細
# /hello <small>[MyIPaddress] [OutgoingPort] [OutgoingIPaddress] </small>

* Unipadから接続が開始されたときに、/hello メッセージが送信されます。

* パラメーターとして自分自身のIPアドレス,接続先のポート,接続先のＩＰアドレスを送付します。

* /helloを受信したアプリケーションは、/config/type メッセージをUnipadに送信して接続を確立してください。

* /hello メッセージはアプリケーションから応答があるまで、5秒に1回程度定期的に繰り返して送信されます。


**OSC接続におけるBroadcastについて(Unipad 1.3.9より追加)**  


* OSC接続の際に、Unipadの接続先設定においてHostを空白にした場合、送信メッセージはBroadcastとして送信されます。

* その場合は、[OutgoingIPaddress]が空白になるので、/config/typeメッセージを応答する前に、/config/network　を応答して、IPアドレスによる接続を確立してください。

* Reference:[Unipad Sequence](#messages_sequence)

# /bye <small>[ipaddress] </small>
* Unipadから接続が解除された際に、/bye　メッセージが送信されます。
* パラメーターとして自分自身のIPアドレスを送付します。


# /update
* Unipadが/config/typeメッセージを受信し、センサー情報を送信可能となった際に /update メッセージが送信されます。

# /touch/start <small>[name]</small>
* Unipadの画面のボタンがタッチされた時に、/touch/start メッセージが送信されます。

* 送信されるボタン名称の一覧


|name|desc|TouchPad|Gamepad|Gamepad16|
|--|--|--|---|---|
|menu|メニューを表示 |&#10004;|&#10004;|&#10004;|
|Up| 十字キー(上) ..(GamePadの時のみ)||&#10004;|&#10004;|
|Down| 十字キー(下)..(GamePadの時のみ)||&#10004;|&#10004;|
|Left| 十字キー(左)..(GamePadの時のみ)||&#10004;|&#10004;|
|Right| 十字キー(右)..(GamePadの時のみ)||&#10004;|&#10004;|
|ButtonA| A|&#10004;|&#10004;|&#10004;|
|ButtonB| B|&#10004;|&#10004;|&#10004;|
|ButtonX| X|||&#10004;|
|ButtonY| Y|||&#10004;|
|ButtonL1| L1|||&#10004;|
|ButtonL2| L2|||&#10004;|
|ButtonR1| R1|||&#10004;|
|ButtonR2| R2|||&#10004;|
|ButtonS1| S1|||&#10004;|
|ButtonS2| S2|||&#10004;|
|TouchArea| タッチエリア(TouchPadの時のみ)|&#10004;||&#10004;|
|TouchArea2| タッチエリア(TouchPadの時のみ)|||&#10004;|


<img src="https://github.com/the6th/Unipad/wiki/images/fig6.gamepad16.jpg" width="400" />



# /touch/end <small>[button1]</small>
* Unipadの画面のボタンから指が離れた時に、/touch/end メッセージが送信されます。


# /touch/repeat <small>[button1],[button2],....</small>

* Unipadの画面のボタンが押され続けている状態の時 /touch/repeat メッセージが送信されます
* パラメーターとしてボタンの名称がカンマ区切りで送信されます。

# /touch/pos <small>[axis-x],[axis-y]</small>
# /touch/pos2 <small>[axis-x],[axis-y]</small>
* TouchPadモードにおけるToucheArea内の触れられているx,y座標を送信します。
* x,y座標共に座標は -0.5～0.5の間で送信されます。
* TouchAreaの中心座標は(0,0)となります。


<img src="https://github.com/the6th/Unipad/wiki/images/fig2-2.touchpos.png" width="300" />




# /sensor/gyroAttitude <small>[x],[y],[z],[w]</small>
* 入力パッドが「姿勢センサー(gyro)」の時にジャイロセンサーの値をx,y,z,wのクオータニオン(**4次元数**)で送信します。
* Unipadの起動しているスマートフォンが机の上におかれた状態で,xとyが0に近くなります。(z値は方角によります)
* デバイスの傾きと床オブジェクトの傾きが連動する玉転がしのような用途に向いています。
* 実際にはUnityにおける、[Gyroscope.attitude](http://docs.unity3d.com/ja/current/ScriptReference/Gyroscope-attitude.html)の値が送信されます。
* Unityは左手系座標です。
<img src="https://github.com/the6th/Unipad/wiki/images/fig4.AxisOfRotation.png" alt="fig4.Axis of rotation" width="300" />

# /sensor/gyroUnbiased <small>[x],[y],[z]</small>
* 入力パッドが「回転センサー(gyro)」の時に、ジャイロセンサーの3軸の回転角度(ラジアン値)をx,y,z(**3次元数**)で送信します。
* デバイスのジャイロスコープで測定されたバイアスなしの回転率を返します
* 回転率は秒あたりのラジアンで 3 軸それぞれのまわりを回転する速度を表す Vector3 として与えられます。
* ちなみに、ラジアンから度への変換計算式は

> 度 = ラジアン × 180 ÷ 円周率

となります。

* 実際にはUnityにおける、[Gyroscope.rotationRateUnbiased](http://docs.unity3d.com/ja/current/ScriptReference/Gyroscope-rotationRateUnbiased.html)の値が送信されます。

# /sensor/audio <small>[volume]</small>
* センサーでaudioVolumeが選択されている時に、マイク入力の音量をfloatで送信します。


# /dialog/clicked/[ID] <small>"[name]"</small>

* /dialog/open でUnipadに表示されたダイアログの選択内容を送信します

* [ID]には/dialog/open で指定されたIDが設定されます。

* [name]にはボタンの名称が入ります。

