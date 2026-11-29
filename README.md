# db-sql-notes

DB設計・SQLの学習ノートです。実務でよく間違えるポイントと、初級〜上級まで使えるSQLのチートシートをまとめています。

## 内容

| ファイル | 内容 |
|---|---|
| [sql-cheatsheet.md](./sql-cheatsheet.md) | SQLとは／実行順序／初級〜上級の構文（JOIN、集計、サブクエリ、CTE、ウィンドウ関数、再帰CTE、UPSERTなど）／関数・DB別方言の早見表／逆引き／レベル別チェックリスト |
| [db-pitfalls.md](./db-pitfalls.md) | N+1問題／インデックス／正規化／SQLアンチパターン／NULL／トランザクション・ロック／ページング／型・ID設計／論理削除／JPA(Hibernate)の罠／運用／レビュー用チェックリスト |
| [nosql-dynamodb.md](./nosql-dynamodb.md) | NoSQLの種類／AWSのNoSQLサービス一覧／RDBとの違い／DynamoDBのキー設計・GSI/LSI・一覧取得とページング／アクセスパターン駆動設計／シングルテーブル設計／制限値／Java例／レビュー用チェックリスト |

## おすすめの読み方

1. **SQLに慣れていない** → `sql-cheatsheet.md` の「実行順序」と「初級」から
2. **基本は書ける** → `sql-cheatsheet.md` の「中級」「上級」、逆引き表
3. **設計・レビューをする** → `db-pitfalls.md` と末尾のチェックリスト
4. **NoSQL（DynamoDB）を使う** → `nosql-dynamodb.md` の「RDBとDynamoDBの考え方の違い」から

## 前提

- RDB（PostgreSQL / MySQL 8 / Oracle）を対象にしています。例は主に標準SQL / PostgreSQL です
- NoSQLはAWS（主にAmazon DynamoDB）を対象にしています
- アプリ側のコード例は Java / Spring Data JPA（Hibernate）です
- DBのバージョンによって使えない構文があります。各ファイルの注記を確認してください
