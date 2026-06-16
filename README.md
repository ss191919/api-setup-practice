# api-setup-practice

## 概要
COACHTECH 教材 Tutorial 11-1「API開発環境の構築と疎通確認」で作成した成果物です。
LaravelでAPIエンドポイントを作成し、Postmanからリクエストを送信してJSONレスポンスが返ることを確認しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- REST API（JSONレスポンス）
- Postman（動作確認）

## 学んだこと
- LaravelでAPIルートを定義する方法
- JSON形式でレスポンスを返す方法
- Postmanを利用したAPIの動作確認方法

## 動作確認
1. Dockerコンテナ起動、./vendor/bin/sail up -d
2. APIへリクエスト送信
 Postmanで http://localhost/api/hello にGETリクエストを送信

## 確認内容
- ステータスコード：200 OK
- JSONレスポンスが返ること
{ "message": "Hello, API!" }