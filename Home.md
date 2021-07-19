## 概要
```
商品販売を目的としたECサイト

下記の2サイトで、運用されることを想定
・一般ユーザーがアカウント登録して、商品購入を行う「フロントサイト」
・販売業者がアカウント登録して、商品登録などを行う「CMS」

テストサイトのため、今回はフロントのみ制作

商品購入の流れ(フロントサイト)
TOPページ -> 商品検索(絞り込み・検索機能) -> カートへ追加 -> ログイン -> 購入
```
[**フロント実装機能**](https://github.com/HirokiYauda/example-shop/wiki/%E3%83%95%E3%83%AD%E3%83%B3%E3%83%88%E5%AE%9F%E8%A3%85%E6%A9%9F%E8%83%BD)

<br>

# フロントサイト
## 開発環境
```
開発言語：PHP 7.4, JavaScript
ミドルウェア：Nginx, MySQL 5.7, memcached
フレームワーク：Laravel 6.2, Vue, Bootstrap
バージョン管理：git
開発マシン：Windows
仮想化：Docker
```
[**仮想環境構築手順**](https://github.com/HirokiYauda/example-shop/blob/develop/README.md)  
[**自動テスト実行方法**](https://github.com/HirokiYauda/example-shop/blob/develop/README.md#%E3%83%86%E3%82%B9%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)  
[**検証で使いそうなコマンド**](https://github.com/HirokiYauda/example-shop/wiki/%E6%A4%9C%E8%A8%BC%E3%81%A7%E4%BD%BF%E3%81%84%E3%81%9D%E3%81%86%E3%81%AA%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)

<br>

## 本番環境
### 本番URL
[**Example Shop**](https://easyexampleshop.tk/)  
```
実際にユーザー登録をして、購入を行っても問題ありません。(購入を行うと、ユーザーに購入完了メールが送信されます)
```

<br>

### 本番環境に関わる各種情報
[**利用したAWSサービス**](https://github.com/HirokiYauda/example-shop/wiki/%E5%88%A9%E7%94%A8%E3%81%97%E3%81%9FAWS%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9)  
[**EC2ミドルウェア構築手順(簡略)**](https://github.com/HirokiYauda/example-shop/wiki/EC2%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E6%A7%8B%E7%AF%89%E6%89%8B%E9%A0%86(%E7%B0%A1%E7%95%A5))  
[**データベース移行方法**](https://github.com/HirokiYauda/example-shop/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E7%A7%BB%E8%A1%8C%E6%96%B9%E6%B3%95)  
[**AWSサービスを使用した際の作業メモ**](https://github.com/HirokiYauda/example-shop/wiki/AWS%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E9%9A%9B%E3%81%AE%E4%BD%9C%E6%A5%AD%E3%83%A1%E3%83%A2)  
[**カート情報のデータ保持について**](https://github.com/HirokiYauda/example-shop/wiki/%E3%82%AB%E3%83%BC%E3%83%88%E6%83%85%E5%A0%B1%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E4%BF%9D%E6%8C%81%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

```
開発言語：PHP 7.4, JavaScript
ミドルウェア：Nginx, MySQL 5.7, memcached
フレームワーク：Laravel 6.2, Vue, Bootstrap
バージョン管理：git
```

<br>

### テストユーザー
|  項目  |  数量  |
| ---- | ---- |
|  メールアドレス  |  test0@example.com  |
|  パスワード  |  password  |

<br>

### カート設定  
|  項目  |  数量  |
| ---- | ---- |
|  カートに入れられる商品数  |  10  |
|  最大で購入可能な数量  |  99  |

<br>

### データ件数  
|  項目  |  数量  |
| ---- | ---- |
|  注文データ  |  10万件  |
|  ユーザーデータ  |  5万件  |
|  商品データ  |  20万件  |

<br>

### AWS構成図<br>
![AWS構成図](https://exampleshop-images.s3.ap-northeast-1.amazonaws.com/exampleshop.drawio.svg?ver=2)

<br>

## タスクリスト
[**タスクリスト**](https://github.com/HirokiYauda/example-shop/projects/1)

<br>

## ドキュメント
- [**設計資料**](https://docs.google.com/spreadsheets/d/197WE0cqlP1UnJaYe4oWYtBJqiSCma6Hc2WTGJVPuRAU/edit?usp=sharing)
```
・ページ一覧
・バリデーション設計
・システム処理
```

- [**初期構築時のワイヤーフレーム**](https://docs.google.com/presentation/d/1gFCkPSi5REWVpZ_8E4m_NDoXym2pxT0N_AXNziVOKL8/edit?usp=sharing)

- [**カート情報のデータ保持について**](https://github.com/HirokiYauda/example-shop/wiki/%E3%82%AB%E3%83%BC%E3%83%88%E6%83%85%E5%A0%B1%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E4%BF%9D%E6%8C%81%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

- [**カートに関する設定値**](https://github.com/HirokiYauda/example-shop/wiki/%E8%A8%AD%E5%AE%9A%E5%80%A4)

- [**共通処理を行っているファイルの場所**](https://github.com/HirokiYauda/example-shop/wiki/%E3%83%95%E3%83%AD%E3%83%B3%E3%83%88%E5%85%B1%E9%80%9A%E5%87%A6%E7%90%86)

- [**テーブル定義書とER図**](https://github.com/HirokiYauda/example-shop/tree/develop/doc)

- [**ダミーデータの入れ方**](https://github.com/HirokiYauda/example-shop/wiki/%E3%83%80%E3%83%9F%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E5%85%A5%E3%82%8C%E6%96%B9)


