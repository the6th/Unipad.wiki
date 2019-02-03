## Unipadについて 
* Unipadは各種プロトコルに対応した汎用的なパッドコントローラーです。
* あらゆる対応デバイスを、スマートフォンからリモート操作することを目的に開発されました。
* iOS/Android向けのアプリケーションとして無料で公開されています。

<img src="https://github.com/the6th/Unipad/wiki/images/fig1.connection.png" width="160" />
<img src="https://github.com/the6th/Unipad/wiki/images/fig2.touchpad.png" width="160" />
<img src="https://github.com/the6th/Unipad/wiki/images/fig3.gamepad.png" height="160" />

## 対応プロトコルについて

* 現在はOSC(Open Sound Protocol)/WebSocket/Socket.ioに対応しています。
* 主にはUnityおよびNode.jsで作成されたアプリケーションとの連動を想定して開発されています。

## 操作パッドや対応センサーの種類について

* Unipadはコントロールパッドや送信するセンサー値を目的に応じて切り替えて利用することができます。
* 現在対応している入力方法は以下の通りです。
 * ゲームパッド
 * タッチパッド
 * 加速度センサー
 * ジャイロセンサー（姿勢センサー）
* またデータを送信するだけでなく、特定フォーマットのメッセージを受信することも可能です。


## どんなことができるのか？

以下のようなアプリケーションにおいて利用されることを想定しています。

* Webサイトのリアルタイム制御

* 大型サイネージの遠隔制御

* テレビ向けコンテンツのコントローラーとして利用

* 多人数同時参加型・協業でのコンピューティング

* IOTデバイス・スマホ以外の外部センサー機器との連動


