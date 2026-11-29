# DB設計・実装でよく間違えるポイントまとめ

> RDB（MySQL / PostgreSQL / Oracle など）を前提に、**実装・設計・レビューで間違えやすい点**をまとめたノート。
> コード例は主に Java / Spring Data JPA（Hibernate）。

## 目次

1. [N+1問題](#1-n1問題)
2. [インデックスの落とし穴](#2-インデックスの落とし穴)
3. [正規化・テーブル設計の間違い](#3-正規化テーブル設計の間違い)
4. [SQLアンチパターン（設計編）](#4-sqlアンチパターン設計編)
5. [NULLの罠](#5-nullの罠)
6. [トランザクション・ロック](#6-トランザクションロック)
7. [ページング](#7-ページング)
8. [データ型の選び方](#8-データ型の選び方)
9. [主キー（ID）設計](#9-主キーid設計)
10. [論理削除の罠](#10-論理削除の罠)
11. [ORM（JPA/Hibernate）特有の罠](#11-ormjpahibernate特有の罠)
12. [運用・マイグレーション](#12-運用マイグレーション)
13. [レビュー用チェックリスト](#13-レビュー用チェックリスト)

---

## 1. N+1問題

### どういう問題か

一覧を1回のSQLで取得（**1**）したあと、各行の関連データを取るために行数分（**N**）のSQLが追加で発行される問題。
件数が少ない開発環境では気づきにくく、**本番データ量で突然遅くなる**のが典型パターン。

```java
@Entity
public class Order {
    @Id Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    Customer customer;

    @OneToMany(mappedBy = "order")
    List<OrderItem> items;
}
```

```java
List<Order> orders = orderRepository.findAll();   // SELECT * FROM orders  ← 1回
for (Order o : orders) {
    System.out.println(o.getCustomer().getName()); // SELECT * FROM customer WHERE id=? ← N回
}
```

注文が1,000件あれば **1 + 1,000 = 1,001回** のSQLが発行される。

### よくある誤解

| 誤解 | 実際 |
|---|---|
| `FetchType.EAGER` にすれば解決する | **解決しない**。JPQLで取得した場合、EAGERでも後から関連ごとにSELECTが飛ぶことがある。しかも不要な場面でも常に読み込まれる |
| LAZYにしておけば安全 | LAZYは「遅らせる」だけ。ループ内でアクセスすればN+1になる |
| 小規模だから気にしなくていい | データは増える。リリース後に発覚すると修正範囲が大きい |

> 基本方針：**関連はすべて `LAZY` にして、必要な箇所でだけまとめて取得する**。
> （`@ManyToOne` / `@OneToOne` はデフォルトがEAGERなので明示的にLAZYを指定する）

### 対策

#### ① JOIN FETCH（JPQL）

```java
@Query("SELECT o FROM Order o JOIN FETCH o.customer")
List<Order> findAllWithCustomer();
```

#### ② @EntityGraph

```java
@EntityGraph(attributePaths = {"customer"})
List<Order> findAll();
```

#### ③ バッチフェッチ（IN句でまとめて取得）

```yaml
# application.yml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

N回のSQLが `WHERE id IN (?, ?, ..., ?)` で **N/100回** 程度にまとまる。
コレクション（`@OneToMany`）の取得に特に有効。

#### ④ DTOで必要な列だけ取得

```java
@Query("""
    SELECT new com.example.OrderSummary(o.id, c.name)
    FROM Order o JOIN o.customer c
    """)
List<OrderSummary> findSummaries();
```

一覧画面など「表示するだけ」の用途ではエンティティを返さないほうが速くて安全。

### JOIN FETCHの注意点

| 罠 | 内容 | 対処 |
|---|---|---|
| コレクションのFETCH + ページング | `@OneToMany` をJOIN FETCHして `Pageable` を使うと、**全件をメモリに読んでからページング**される（Hibernateが警告を出す） | 親だけページングで取得 → 子はバッチフェッチ |
| 複数の `List` を同時にFETCH | `MultipleBagFetchException` が発生 | 片方を `Set` にする／クエリを分ける／バッチフェッチ |
| 重複行 | 1対多をJOINすると親が子の数だけ重複する | `DISTINCT` を付ける（Hibernate 6では自動で重複除去される） |

### 検出方法

- SQLログを出す：`spring.jpa.show-sql=true` または `logging.level.org.hibernate.SQL=DEBUG`
- 発行SQL数を確認：`hibernate.generate_statistics=true`
- テストで発行回数をアサートする（例：datasource-proxy などでクエリ数を数える）
- **同じ形のSELECTがログに大量に並んでいたらN+1を疑う**

### 関連：LazyInitializationException と Open Session in View

- トランザクション外でLAZY関連にアクセスすると `LazyInitializationException`
- Spring Bootは `spring.jpa.open-in-view=true` がデフォルト。View層までセッションが開いたままなので例外は出ないが、**N+1が画面描画中に隠れて発生する**
- 推奨：`open-in-view=false` にして、サービス層で必要なデータを取り切る

---

## 2. インデックスの落とし穴

### インデックスが効かない書き方

| NG | 理由 | OK |
|---|---|---|
| `WHERE YEAR(created_at) = 2026` | 列に関数を適用すると使えない | `WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'` |
| `WHERE price * 1.1 > 1000` | 列に演算 | `WHERE price > 1000 / 1.1` |
| `WHERE name LIKE '%田中'` | 中間・後方一致 | 前方一致 `LIKE '田中%'`、または全文検索 |
| `WHERE tel = 09012345678`（列はVARCHAR） | 暗黙の型変換 | `WHERE tel = '09012345678'` |
| `WHERE a = 1 OR b = 2` | ORは使えないことがある | `UNION` に分ける、または両方にインデックス |
| `WHERE status != 'DONE'` | 否定条件は範囲が広い | 肯定条件で書けないか検討 |

> PostgreSQLの式インデックスや、MySQL 8の関数インデックスなどで回避できる場合もある。

### 複合インデックスの順序

`INDEX (a, b, c)` の場合（**左端一致の原則**）：

| 条件 | 使われるか |
|---|---|
| `WHERE a = ?` | ✅ |
| `WHERE a = ? AND b = ?` | ✅ |
| `WHERE b = ?` | ❌（先頭の `a` がない） |
| `WHERE a = ? AND c = ?` | △（`a` の部分だけ） |
| `WHERE a > ? AND b = ?` | △（範囲条件以降の列は効きにくい） |

**等価条件の列を前に、範囲条件の列を後ろに**置くのが基本。

### その他の間違い

- **貼りすぎ**：INSERT/UPDATE/DELETEのたびに全インデックスが更新される。書き込みが多いテーブルでは逆効果
- **カーディナリティが低い列**（性別、フラグなど）単独のインデックスはほぼ効かない
- **外部キー列にインデックスがない**：JOINや親削除時に全件走査になる（MySQLのInnoDBは自動作成、PostgreSQLは自動作成されない）
- **推測でチューニングする**：必ず `EXPLAIN`（PostgreSQLなら `EXPLAIN ANALYZE`）で実行計画を確認する

---

## 3. 正規化・テーブル設計の間違い

### 正規化の要点

| 正規形 | ルール | 違反例 |
|---|---|---|
| 第1正規形 | 1セルに1つの値。繰り返し列を持たない | `tags = 'java,sql,aws'`、`tel1, tel2, tel3` |
| 第2正規形 | 主キーの**一部**だけに依存する列を持たない | `(注文ID, 商品ID)` が主キーなのに `商品名` を持つ |
| 第3正規形 | 主キー以外の列に依存する列を持たない | `郵便番号` から決まる `住所` を同じテーブルに持つ |

### よくある間違い

- **正規化しないまま「後で直す」**：データが入った後の分割は非常にコストが高い
- **過度な正規化**：何でも分割してJOINだらけになり、性能も可読性も落ちる
- **非正規化の理由を残さない**：性能のために意図的に冗長化するのはOK。ただし**更新時の整合性をどう保つか**（トリガー、アプリ、バッチ）をセットで決めて記録する
- **履歴を持つべき値を上書きする**：注文時の商品価格を商品マスタから参照していると、価格改定で過去の注文金額が変わってしまう。**「その時点の値」は明細側にコピーして持つ**

---

## 4. SQLアンチパターン（設計編）

書籍『SQLアンチパターン』（Bill Karwin）で紹介されている代表的なものを中心に整理。

### ジェイウォーク（カンマ区切りで複数値を持つ）

```sql
-- NG
CREATE TABLE products (id INT, tag_ids VARCHAR(100)); -- '1,5,12'
```

検索に `LIKE` が必要、外部キー制約がかけられない、件数集計ができない。
→ **交差テーブル（中間テーブル）を作る**

```sql
CREATE TABLE product_tags (
  product_id INT REFERENCES products(id),
  tag_id     INT REFERENCES tags(id),
  PRIMARY KEY (product_id, tag_id)
);
```

### ナイーブツリー（親IDだけで階層を表現）

`parent_id` だけだと「ある部署の配下すべて」を取るのに再帰が必要。

| 方式 | 特徴 |
|---|---|
| 隣接リスト（parent_id） | シンプル。再帰CTE（`WITH RECURSIVE`）が使えるDBなら現実的 |
| 経路列挙（`path = '/1/4/7/'`） | 配下の検索が簡単。移動時の更新が大変 |
| 閉包テーブル | 先祖-子孫の全組み合わせを別テーブルに保持。検索・移動とも扱いやすいが行数が増える |

```mermaid
erDiagram
    DEPARTMENT ||--o{ DEPT_TREE : ancestor
    DEPARTMENT ||--o{ DEPT_TREE : descendant
    DEPARTMENT { int id string name }
    DEPT_TREE { int ancestor_id int descendant_id int depth }
```

### EAV（エンティティ・アトリビュート・バリュー）

```sql
-- NG: 何でも入る汎用テーブル
CREATE TABLE attributes (entity_id INT, attr_name VARCHAR(50), attr_value VARCHAR(255));
```

型チェックができない、必須制約がかけられない、1件取るのにピボットが必要。
→ 属性が決まっているなら**普通に列を定義する**。可変ならJSON型列（PostgreSQLのJSONBなど）も選択肢。

### ポリモーフィック関連

```sql
-- NG: comment_type によって参照先テーブルが変わる
CREATE TABLE comments (id INT, target_type VARCHAR(20), target_id INT);
```

外部キー制約がかけられない。
→ 参照先ごとに交差テーブルを作る、または共通の親テーブルを作る。

### キーレスエントリ（外部キー制約を張らない）

「アプリで整合性を保つから不要」→ 実際にはバッチや手作業の更新で孤児レコードが生まれる。
**原則として外部キーは張る**。張らない場合は理由を明記する。

### その他

| アンチパターン | 内容 | 対策 |
|---|---|---|
| マルチカラムアトリビュート | `tel1, tel2, tel3` | 子テーブルに分ける |
| メタデータトリブル | `sales_2025`, `sales_2026` のように年ごとにテーブルを作る | 1テーブル＋パーティショニング |
| ラウンディングエラー | 金額に `FLOAT` / `DOUBLE` | `DECIMAL` / `NUMERIC` |
| 31フレーバー | 選択肢を `ENUM` / `CHECK` に直書き | 選択肢が変わるならマスタテーブル化 |
| IDリクワイアド | 全テーブルに無条件で `id` を付ける（交差テーブルにも） | 交差テーブルは複合主キーで十分なことが多い |
| インプリシットカラム | `SELECT *` | 必要な列を明示する |
| リーダブルパスワード | パスワードを平文保存 | ハッシュ化（bcrypt等）。アプリ側で処理 |
| SQLインジェクション | 文字列連結でSQLを組み立てる | プレースホルダ（PreparedStatement）を使う |

---

## 5. NULLの罠

| 書き方 | 結果 | 理由 |
|---|---|---|
| `WHERE col = NULL` | 常に0件 | NULLとの比較は `UNKNOWN`。`IS NULL` を使う |
| `WHERE col != 'A'` | NULLの行は**含まれない** | 同上。含めたいなら `OR col IS NULL` |
| `WHERE id NOT IN (SELECT x FROM t)` | サブクエリにNULLが1つでもあると**0件** | `NOT EXISTS` を使う |
| `COUNT(col)` | NULLを数えない | 全行なら `COUNT(*)` |
| `AVG(col)` | NULL行を分母から除外 | 0として扱うなら `AVG(COALESCE(col, 0))` |
| `'abc' \|\| NULL` | NULL（DBによる） | `COALESCE` で置換 |
| `UNIQUE` 制約 | 多くのDBでNULLは複数行入る | 意図した挙動か確認 |

> 方針：**NULLを許容する理由がない列は `NOT NULL` にする**。「不明」「未設定」「該当なし」の区別が必要ならNULLに意味を詰め込まず、別の列や値で表現する。

---

## 6. トランザクション・ロック

### 分離レベルと発生する現象

| 分離レベル | ダーティリード | ノンリピータブルリード | ファントムリード |
|---|---|---|---|
| READ UNCOMMITTED | 発生 | 発生 | 発生 |
| READ COMMITTED | ― | 発生 | 発生 |
| REPEATABLE READ | ― | ― | 発生（※） |
| SERIALIZABLE | ― | ― | ― |

※ 標準SQLの定義。MySQL（InnoDB）やPostgreSQLのREPEATABLE READでは実装上ほぼ防がれる。

**デフォルト値はDBによって違う**：MySQLは REPEATABLE READ、PostgreSQL・Oracle は READ COMMITTED。
DBを移行するときに挙動が変わるので注意。

### ロストアップデート（更新の消失）

AとBが同じレコードを読み、それぞれ更新すると、後から書いた方が先の更新を上書きしてしまう。

```java
// 楽観ロック：更新時にバージョンを比較し、変わっていれば例外
@Entity
public class Stock {
    @Id Long id;
    int quantity;
    @Version Long version;
}
```

| 方式 | 使いどころ |
|---|---|
| 楽観ロック（`@Version`） | 競合が少ない。画面での編集など |
| 悲観ロック（`SELECT ... FOR UPDATE`） | 競合が多い。在庫の減算など |
| 条件付きUPDATE | `UPDATE stock SET qty = qty - 1 WHERE id = ? AND qty > 0` のようにSQL1文で完結させる |

### デッドロック

- 複数テーブル・複数行を更新するときは**ロックを取る順番を統一する**（例：常にID昇順）
- トランザクションを短くする。**外部API呼び出しやファイル処理をトランザクション内に入れない**
- デッドロックは完全には防げない前提で、リトライ処理を用意する

### Springの `@Transactional` の罠

| 罠 | 内容 |
|---|---|
| 自己呼び出し | 同じクラス内のメソッドから呼ぶとプロキシを経由しないので**トランザクションが効かない** |
| privateメソッド | プロキシで横取りできないので効かない |
| チェック例外 | デフォルトでは `RuntimeException` と `Error` のみロールバック。チェック例外は**コミットされる** → `rollbackFor = Exception.class` |
| 例外の握りつぶし | `catch` して例外を投げ直さないとロールバックされない |
| 読み取り専用 | 参照系は `@Transactional(readOnly = true)` にすると最適化が効く場合がある |

---

## 7. ページング

### OFFSETが深いと遅い

```sql
SELECT * FROM logs ORDER BY id LIMIT 20 OFFSET 1000000;
```

DBは100万件を読み飛ばしてから20件返すので、ページが後ろに行くほど遅くなる。

→ **キーセットページング（シーク法）**：前ページの最後のキーを条件にする

```sql
SELECT * FROM logs WHERE id > :lastId ORDER BY id LIMIT 20;
```

（「任意のページ番号にジャンプ」ができない代わりに常に高速。無限スクロールなどに向く）

### ORDER BYが一意でない

`ORDER BY created_at` だけだと同じ時刻の行の順序が保証されず、**ページをまたいで重複・欠落**が起きる。
→ `ORDER BY created_at, id` のように一意になる列を最後に加える。

### ORDER BYなしのLIMIT

順序は保証されない。「たまたまID順に見えていた」が実行計画の変化で崩れる。

---

## 8. データ型の選び方

| 用途 | NG | OK | 理由 |
|---|---|---|---|
| 金額 | `FLOAT`, `DOUBLE` | `DECIMAL(15,2)` など | 浮動小数点は誤差が出る（Javaでも `BigDecimal`） |
| 日付・日時 | `VARCHAR` | `DATE`, `TIMESTAMP` | 比較・計算・不正値チェックができない |
| タイムゾーン | 何も考えない | UTCで保存し表示時に変換／タイムゾーン付き型 | サーバー移設や海外対応で時刻がずれる |
| 電話番号・郵便番号 | `INT` | `VARCHAR` | 先頭の0が消える。計算しない値は文字列 |
| フラグ | `CHAR(1)` に 'Y'/'N'/'1'/'0' が混在 | `BOOLEAN` または値を統一 | 表記ゆれ |
| 文字コード（MySQL） | `utf8` | `utf8mb4` | `utf8`（utf8mb3）は絵文字や一部の漢字が入らない |

`VARCHAR` の長さは「とりあえず255」ではなく、業務上の最大長＋余裕で決めて、アプリ側のバリデーションと揃える。

---

## 9. 主キー（ID）設計

### 自然キー vs サロゲートキー

| | 自然キー（社員番号、メールアドレスなど） | サロゲートキー（連番、UUID） |
|---|---|---|
| メリット | 意味がある。重複チェックが自然 | 変更されない。結合が単純 |
| デメリット | **業務ルール変更で値が変わる**（メールアドレス変更など） | 別途ユニーク制約が必要 |

→ 主キーはサロゲートキーにして、**業務上一意な値には別途 `UNIQUE` 制約**を付けるのが無難。

### 連番 vs UUID

| | 連番（AUTO_INCREMENT / SEQUENCE） | UUID v4 | UUID v7 |
|---|---|---|---|
| サイズ | 小さい | 16バイト | 16バイト |
| インデックス効率 | 良い | **悪い**（ランダムなので挿入位置がばらける） | 良い（時刻順） |
| 推測されにくさ | URLに出すと件数や他IDが推測される | 高い | 生成時刻は分かる |
| 分散生成 | 難しい | 容易 | 容易 |

UUIDを使うなら時刻順に並ぶ **UUID v7**（RFC 9562）が選択肢。

---

## 10. 論理削除の罠

`deleted_flag` / `deleted_at` による論理削除はよく使われるが、問題も多い。

| 罠 | 内容 |
|---|---|
| WHERE句の付け忘れ | 全クエリに `AND deleted_flag = false` が必要。1箇所漏れると削除済みデータが表示される |
| ユニーク制約が壊れる | 削除済みと同じメールアドレスで再登録できない |
| 外部キーの意味が曖昧 | 親が論理削除されても子は残る |
| データが溜まり続ける | テーブル肥大化で性能劣化 |

対策の例：

- **履歴（アーカイブ）テーブルに移動して物理削除**する
- PostgreSQLなら部分インデックス：`CREATE UNIQUE INDEX ... ON users(email) WHERE deleted_at IS NULL`
- Hibernateの `@SQLRestriction`（旧 `@Where`）で条件を自動付与（ただしネイティブクエリには効かない）
- 「本当に論理削除が必要か」を最初に確認する（監査要件なら履歴テーブルの方が適切なことが多い）

---

## 11. ORM（JPA/Hibernate）特有の罠

| 罠 | 内容 | 対策 |
|---|---|---|
| `equals` / `hashCode` | IDで実装すると、保存前（ID=null）と保存後で値が変わり `HashSet` から消える | 業務キーで実装する、またはIDがnullのときの扱いを決める |
| `toString` の循環参照 | 双方向関連を `toString` に含めると無限ループ／意図しないLAZYロード | 関連フィールドを除外（Lombokの `@ToString.Exclude`） |
| JSONシリアライズの循環 | エンティティをそのままAPIで返すと循環やLAZYロードが起きる | **エンティティを直接返さずDTOに変換** |
| `CascadeType.ALL` の乱用 | 親の削除で意図しない子まで消える | 必要なCascadeだけ指定する |
| 大量データの一括処理 | 永続化コンテキストにエンティティが溜まりメモリ不足 | 一定件数ごとに `flush()` / `clear()`、またはJDBC/一括UPDATE文 |
| 一括UPDATE後の不整合 | `@Modifying` のJPQL更新は永続化コンテキストを経由しない | `@Modifying(clearAutomatically = true)` |
| `save()` の誤解 | 管理状態のエンティティは `save()` しなくてもコミット時に更新される（ダーティチェック） | 「保存してないのに更新された」はこれ |

---

## 12. 運用・マイグレーション

- **スキーマ変更はマイグレーションツールで管理**（Flyway、Liquibaseなど）。手作業でのALTERは環境差分の原因
- **大きなテーブルへのALTER**は長時間ロックになることがある。本番データ量で事前に所要時間を測る
- **カラム削除・名前変更は段階的に**：①新カラム追加 → ②両方に書き込み → ③読み込み切り替え → ④旧カラム削除（無停止リリースの場合）
- **本番での一括UPDATE/DELETE**は、事前に `SELECT COUNT(*)` で対象件数を確認し、トランザクション内で実行して件数を確かめてからコミット
- **コネクションプール枯渇**：長いトランザクションやコネクションの返却漏れで発生。プールサイズを増やす前に原因を探す
- **バックアップは「リストアできること」まで確認**する

---

## 13. レビュー用チェックリスト

### 設計

- [ ] カンマ区切りや繰り返し列（`xxx1, xxx2`）がない
- [ ] 外部キー制約が張られている（張らない場合は理由がある）
- [ ] NULLを許容する列には理由がある
- [ ] 業務上一意な値に `UNIQUE` 制約がある
- [ ] 金額が `DECIMAL`、日時が日時型になっている
- [ ] 「その時点の値」（注文時の価格など）を明細側に持っている
- [ ] 論理削除を使う場合、ユニーク制約と検索条件の扱いが決まっている

### 実装・SQL

- [ ] ループ内でSQLやLAZY関連のアクセスをしていない（N+1）
- [ ] WHERE句で列に関数・演算を適用していない
- [ ] `SELECT *` を使っていない
- [ ] `NOT IN` にNULLが混ざる可能性がない（`NOT EXISTS` を検討）
- [ ] ページングの `ORDER BY` が一意になっている
- [ ] 文字列連結でSQLを組み立てていない
- [ ] 主要なクエリの実行計画（`EXPLAIN`）を確認した

### トランザクション

- [ ] トランザクション内で外部API呼び出しなど時間のかかる処理をしていない
- [ ] 同時更新が起きうる箇所に楽観ロック／悲観ロックがある
- [ ] `@Transactional` が自己呼び出しやprivateメソッドで無効になっていない
- [ ] チェック例外で正しくロールバックされる

### テスト

- [ ] 本番相当の件数でパフォーマンスを確認した
- [ ] 発行SQL数を確認した（N+1の検出）
- [ ] 同時実行（2ユーザー同時更新）のケースを確認した
- [ ] NULL・空文字・境界値のデータでテストした

---

## 参考

- Bill Karwin『SQLアンチパターン』（オライリー・ジャパン）
- ミック『達人に学ぶDB設計 徹底指南書』（翔泳社）
- 各DBの公式ドキュメント（MySQL / PostgreSQL / Oracle）
- Hibernate ORM User Guide
