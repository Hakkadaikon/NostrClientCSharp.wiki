# NostrClientCSharp

## 概要
Nostrクライアント。
仕様は本Wikiにまとめる。

## 目的
* 商用品質までは求めないが、アプリの完成まで持っていき成功体験を積む。(MUST)
* モブプログラミングを通して、以下の知識習得を行う。(SHOULD)
  * Nostrのプロトコルに関する知識
  * Bitcoinのライトニングネットワークに関する知識
  * TwitterライクなSNSの開発に関する知識
  * C#ないしMAUI Blazorを使った開発に関する知識
  * ソフトウェア開発に関する知識
  * CI/CD
  * 自動テスト
  * アジャイル開発

## 必要な知識
### Nostrに関する基礎知識
* [分散型SNSプロトコル nostrの解説](https://www.youtube.com/watch?v=vB905DhX9nQ)
* [NIP(Nostrプロトコルの仕様)](https://github.com/nostr-protocol/nips) ※ [NIPの翻訳PJ](https://github.com/nostr-jp/nips-ja)もあります
  * NIP-01: Basic protocol flow description
  * NIP-02: Follow List
  * NIP-05: Mapping Nostr keys to DNS-based internet identifiers
  * NIP-10: Conventions for clients' use of e and p tags in text events
  * NIP-18: Reposts
  * NIP-25: Reactions
  * NIP-57: Lightning Zaps
* C#でサンプルコードを準備予定 (発火大根)
* C#に関する知識
  * 基本的に全員あるものとする
* MAUI Blazorに関する知識

## 機能要件
[nostter](https://nostter.app/)ライクな簡易Nostrクライアントを開発する

### MUST
* ログイン (NIP-01)
* 秘密鍵によるログイン
* 鍵を生成・アカウントの作成
* タイムラインの閲覧 (NIP-01/NIP-02)
* 自分のフォロータイムライン
* グローバルタイムライン(接続リレー内の投稿を全て見れる)
* 特定ユーザーのプロフィール + タイムライン
* 自分のプロフィール編集 (NIP-01)
* アクション
* ポスト (NIP-01)
* リプライ (NIP-10)
* リポスト (NIP-18)
* 引用ポスト (NIP-18)
* リアクション (NIP-25)
* フォロー/リムーブ (NIP-XX)
* zap (NIP-57)
* Bitcoinのライトニングネットワークによる投げ銭

### SHOULD
* ログインせずにタイムラインをのぞき見する機能 (NIP-01)
* ドメイン認証 (NIP-05)
* 受信したEVENTを検証する機能 (NIP-01)
* NSFW の投稿をはじく機能 (NIP-36)
*  通知機能 (通知画面で自分に対するアクションが見れる)
* リアクション通知
* リプライ通知
* 引用ポスト通知
* リアクション通知
* zap通知
