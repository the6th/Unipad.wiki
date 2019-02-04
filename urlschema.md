

「Unipad」には、接続先情報を外部から制御するための外部連携仕様が定められています。

この連携仕様により、スマートフォンのWEBブラウザ、QRコードなどから「Unipad」を起動し、任意の接続先へ接続することができます。



### URLスキーム
* URLスキーム 	unipad://
* 文字コード	UTF-8
* パラメーターはURLエンコードして指定してください


* パラメーターは記載する順番・位置が決まっています。

`
unipad://{addr}/{port}/{protocol}/{name}/{padtype}/{options}
`

* また、Unipadをインストールしていない場合は、GooglePlay/AppStoreへリダイレクトさせる専用のURLも用意しています。
* 利用する場合はURLSchemaの代わりに、http://unipad.digitalray.co.jp/l/　と記載します。

`
http://unipad.digitalray.co.jp/l/{addr}/{port}/{protocol}/{name}/{padtype}/{options}
`

### パラメーター一覧

|パラメータ名|内容|
|---|---|
|addr|接続先のホスト名もしくはIPアドレス|
|port|接続先のポート番号|
|protocol|接続方式を数値にて指定i<br/>0:OSC/1:WEBSOCKET/2:SOCKETIO|
|name|この接続につける名称。接続履歴表示時に利用されます。|
|padtype|GAMEPAD もしくは　TOUCHPAD を指定 |
|options|autostartと記述すると、Unipad起動時に自動的に指定したパラメーターへ接続を開始します。 |


### 具体例

* Unipadを起動する
```
unipad://
```

* 192.168.255.174:6666 へOSCで接続する。表示するコントローラーはGAMEPAD
```
unipad://192.168.255.174/6666/0/test/GAMEPAD/autostart
```
* unipad.digitalray.co.jp:8080 へSocket.ioで接続する
```
unipad://unipad.digitalray.co.jp/8080/2/unipadtest/TOUCHPAD/autostart
```

* unipad.digitalray.co.jp:8080 へSocket.ioで接続する。未インストールの場合はダウンロードページへ
```
http://unipad.digitalray.co.jp/l/unipad.digitalray.co.jp/8080/2/unipadtest/TOUCHPAD/autostart
```



