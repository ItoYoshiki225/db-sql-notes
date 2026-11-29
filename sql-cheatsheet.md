# SQL入門 & チートシート（初級〜上級）

> SQLの基本からウィンドウ関数・再帰CTEまでを1ファイルにまとめたノート。
> 例は主に **標準SQL / PostgreSQL** で書いています。MySQL・Oracleとの違いは [DB別の方言](#db別の方言早見表) を参照。
> 間違えやすい設計・性能の話は [db-pitfalls.md](./db-pitfalls.md) にまとめています。

## 目次

- [SQLとは](#sqlとは)
- [サンプルテーブル](#サンプルテーブル)
- [SQLの実行順序（最重要）](#sqlの実行順序最重要)
- [初級](#初級)
- [中級](#中級)
- [上級](#上級)
- [よく使う関数](#よく使う関数)
- [DB別の方言早見表](#db別の方言早見表)
- [逆引き：こういうときはこう書く](#逆引きこういうときはこう書く)
- [レベル別の習得チェック](#レベル別の習得チェック)

---

## SQLとは

**SQL（Structured Query Language）** は、リレーショナルデータベース（RDB）を操作するための言語。

特徴：

- **宣言的な言語**：手順（どうやって取るか）ではなく、**何が欲しいか**を書く。取得方法はDBのオプティマイザが決める
- **集合を扱う**：1行ずつループするのではなく、テーブル（行の集合）に対して操作する
- **標準規格がある**（ISO/IEC 9075）が、DBごとに方言がある

### SQLの分類

| 分類 | 正式名称 | 役割 | 主な命令 |
|---|---|---|---|
| **DDL** | Data Definition Language | テーブルなどの構造を定義 | `CREATE` `ALTER` `DROP` `TRUNCATE` |
| **DML** | Data Manipulation Language | データを操作 | `SELECT` `INSERT` `UPDATE` `DELETE` |
| **DCL** | Data Control Language | 権限を管理 | `GRANT` `REVOKE` |
| **TCL** | Transaction Control Language | トランザクションを制御 | `BEGIN` `COMMIT` `ROLLBACK` `SAVEPOINT` |

> `SELECT` をDQL（Data Query Language）として分けることもある。

---

## サンプルテーブル

以降の例はこのテーブルを使う。

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "ordered in"
    employees ||--o{ employees : manages
```

```sql
CREATE TABLE customers (
  id         INT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  prefecture VARCHAR(10),
  created_at DATE NOT NULL
);

CREATE TABLE products (
  id       INT PRIMARY KEY,
  name     VARCHAR(100) NOT NULL,
  category VARCHAR(30) NOT NULL,
  price    DECIMAL(10, 0) NOT NULL
);

CREATE TABLE orders (
  id          INT PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customers(id),
  ordered_at  DATE NOT NULL,
  status      VARCHAR(20) NOT NULL  -- 'NEW' / 'SHIPPED' / 'CANCELED'
);

CREATE TABLE order_items (
  order_id   INT REFERENCES orders(id),
  product_id INT REFERENCES products(id),
  quantity   INT NOT NULL,
  unit_price DECIMAL(10, 0) NOT NULL,  -- 注文時点の単価
  PRIMARY KEY (order_id, product_id)
);

CREATE TABLE employees (
  id         INT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  manager_id INT REFERENCES employees(id),  -- 上司（社長はNULL）
  salary     INT NOT NULL
);
```

---

## SQLの実行順序（最重要）

**書く順番と実行される順番は違う。** ここを理解すると多くのエラーの理由が分かる。

| 書く順 | 句 | 実行順 |
|---|---|---|
| 1 | `SELECT` | **5** |
| 2 | `FROM` / `JOIN` | **1** |
| 3 | `WHERE` | **2** |
| 4 | `GROUP BY` | **3** |
| 5 | `HAVING` | **4** |
| 6 | `ORDER BY` | **6** |
| 7 | `LIMIT` / `OFFSET` | **7** |

この順序から分かること：

- `WHERE` で `SELECT` の別名（エイリアス）は使えない（まだ作られていない）
- `ORDER BY` では別名が使える（`SELECT` の後だから）
- 集計関数（`SUM` など）の条件は `WHERE` ではなく `HAVING` に書く
- ウィンドウ関数は `SELECT` で計算されるので、`WHERE` で絞り込めない → サブクエリかCTEで包む

```sql
-- NG: WHERE で別名は使えない
SELECT price * 1.1 AS tax_price FROM products WHERE tax_price > 1000;

-- OK
SELECT price * 1.1 AS tax_price FROM products WHERE price * 1.1 > 1000;
```

---

## 初級

### SELECT（取得）

```sql
SELECT * FROM customers;                         -- 全列（実務では非推奨）
SELECT id, name FROM customers;                  -- 列を指定
SELECT name AS customer_name FROM customers;     -- 別名
SELECT DISTINCT prefecture FROM customers;       -- 重複を除く
```

### WHERE（絞り込み）

```sql
SELECT * FROM products WHERE price >= 1000;
SELECT * FROM products WHERE category = '書籍' AND price < 3000;
SELECT * FROM products WHERE category = '書籍' OR category = '文具';
SELECT * FROM products WHERE category IN ('書籍', '文具');
SELECT * FROM products WHERE price BETWEEN 1000 AND 3000;   -- 両端を含む
SELECT * FROM customers WHERE name LIKE '田中%';            -- 前方一致
SELECT * FROM customers WHERE name LIKE '_中%';             -- _ は任意の1文字
SELECT * FROM customers WHERE prefecture IS NULL;           -- NULL判定は IS
```

| 演算子 | 意味 |
|---|---|
| `=` `<>`（`!=`） | 等しい／等しくない |
| `<` `<=` `>` `>=` | 大小比較 |
| `IN (...)` | いずれかに一致 |
| `BETWEEN a AND b` | a以上b以下 |
| `LIKE` | パターン一致（`%`：0文字以上、`_`：1文字） |
| `IS NULL` / `IS NOT NULL` | NULL判定 |

> ⚠️ `AND` は `OR` より優先される。混ぜるときは **かっこを付ける**。
> `WHERE a = 1 OR b = 2 AND c = 3` は `a = 1 OR (b = 2 AND c = 3)` と解釈される。

### ORDER BY / LIMIT（並び替え・件数制限）

```sql
SELECT * FROM products ORDER BY price DESC;            -- 降順
SELECT * FROM products ORDER BY category, price DESC;  -- 複数キー
SELECT * FROM products ORDER BY price DESC LIMIT 5;    -- 上位5件
SELECT * FROM products ORDER BY id LIMIT 10 OFFSET 20; -- 21〜30件目
```

> `ORDER BY` を書かないと **順序は保証されない**。

### INSERT / UPDATE / DELETE（更新系）

```sql
INSERT INTO customers (id, name, prefecture, created_at)
VALUES (1, '田中太郎', '東京都', '2026-01-10');

INSERT INTO customers (id, name, prefecture, created_at)   -- 複数行
VALUES (2, '佐藤花子', '大阪府', '2026-02-01'),
       (3, '鈴木一郎', NULL,     '2026-03-15');

UPDATE products SET price = price * 1.1 WHERE category = '書籍';

DELETE FROM orders WHERE status = 'CANCELED';
```

> ⚠️ **`UPDATE` / `DELETE` で `WHERE` を忘れると全件が対象になる。**
> 実行前に同じ条件で `SELECT COUNT(*)` して件数を確認する習慣をつける。

### CREATE / ALTER / DROP（テーブル定義）

```sql
CREATE TABLE tags (id INT PRIMARY KEY, name VARCHAR(30) NOT NULL UNIQUE);
ALTER TABLE customers ADD COLUMN email VARCHAR(255);
ALTER TABLE customers DROP COLUMN email;
DROP TABLE tags;
TRUNCATE TABLE logs;   -- 全行削除（高速。DBによってはロールバック不可）
```

### 主な制約

| 制約 | 意味 |
|---|---|
| `PRIMARY KEY` | 主キー（一意かつNOT NULL） |
| `NOT NULL` | NULL禁止 |
| `UNIQUE` | 重複禁止 |
| `DEFAULT 値` | 省略時の値 |
| `CHECK (条件)` | 値の条件 |
| `REFERENCES 表(列)` | 外部キー |

---

## 中級

### 集計関数と GROUP BY

```sql
SELECT COUNT(*) FROM orders;                 -- 行数
SELECT COUNT(prefecture) FROM customers;     -- NULL以外の数
SELECT SUM(quantity), AVG(unit_price), MAX(unit_price), MIN(unit_price)
FROM order_items;

-- カテゴリ別の商品数と平均価格
SELECT category, COUNT(*) AS cnt, AVG(price) AS avg_price
FROM products
GROUP BY category;
```

> `GROUP BY` を使うと、`SELECT` に書けるのは **GROUP BYした列と集計関数だけ**。

### HAVING（集計結果の絞り込み）

```sql
-- 商品が5件以上あるカテゴリ
SELECT category, COUNT(*) AS cnt
FROM products
GROUP BY category
HAVING COUNT(*) >= 5;
```

| | WHERE | HAVING |
|---|---|---|
| タイミング | 集計の**前** | 集計の**後** |
| 対象 | 元の行 | グループ |
| 集計関数 | 使えない | 使える |

### JOIN（結合）

```sql
-- INNER JOIN：両方に存在する行だけ
SELECT o.id, c.name, o.ordered_at
FROM orders o
INNER JOIN customers c ON c.id = o.customer_id;

-- LEFT JOIN：左側は全件。右側がなければNULL
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id;

-- 3テーブル以上
SELECT o.id, p.name, oi.quantity
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
JOIN products p     ON p.id = oi.product_id;
```

| JOIN | 結果 |
|---|---|
| `INNER JOIN` | 両方に一致する行のみ |
| `LEFT (OUTER) JOIN` | 左は全件＋右の一致行（なければNULL） |
| `RIGHT (OUTER) JOIN` | 右は全件＋左の一致行（LEFTに書き換えるのが一般的） |
| `FULL (OUTER) JOIN` | 両方全件（MySQLは未対応） |
| `CROSS JOIN` | 全組み合わせ（直積） |
| 自己結合 | 同じテーブル同士を結合（上司と部下など） |

#### LEFT JOINの典型的な間違い

```sql
-- NG: WHERE に右テーブルの条件を書くと、実質 INNER JOIN になる
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'SHIPPED';        -- 注文がない顧客（o.status が NULL）が消える

-- OK: 右テーブルの条件は ON に書く
SELECT c.name, o.id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'SHIPPED';
```

#### 「〜がない」データを探す（アンチ結合）

```sql
-- 一度も注文していない顧客
SELECT c.*
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

### サブクエリ

```sql
-- スカラーサブクエリ（1つの値を返す）
SELECT name, price, (SELECT AVG(price) FROM products) AS avg_price
FROM products;

-- WHERE 内のサブクエリ
SELECT * FROM products
WHERE price > (SELECT AVG(price) FROM products);

-- IN
SELECT * FROM customers
WHERE id IN (SELECT customer_id FROM orders WHERE ordered_at >= '2026-11-01');

-- 相関サブクエリ（外側の行ごとに評価）：カテゴリ内で平均より高い商品
SELECT * FROM products p
WHERE price > (SELECT AVG(price) FROM products WHERE category = p.category);
```

### EXISTS / NOT EXISTS

```sql
-- 注文がある顧客
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- 注文がない顧客
SELECT * FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

> ⚠️ `NOT IN (サブクエリ)` はサブクエリの結果にNULLが1つでもあると **0件になる**。否定は `NOT EXISTS` を使うのが安全。

### CASE式（条件分岐）

```sql
SELECT name, price,
  CASE
    WHEN price >= 10000 THEN '高価格'
    WHEN price >= 3000  THEN '中価格'
    ELSE '低価格'
  END AS price_rank
FROM products;

-- 集計と組み合わせる（条件付き集計）
SELECT
  COUNT(CASE WHEN status = 'NEW'      THEN 1 END) AS new_cnt,
  COUNT(CASE WHEN status = 'SHIPPED'  THEN 1 END) AS shipped_cnt,
  COUNT(CASE WHEN status = 'CANCELED' THEN 1 END) AS canceled_cnt
FROM orders;
```

> PostgreSQLでは `COUNT(*) FILTER (WHERE status = 'NEW')` とも書ける。

### UNION / INTERSECT / EXCEPT（集合演算）

```sql
SELECT name FROM customers
UNION                    -- 重複を除いて結合
SELECT name FROM employees;

SELECT name FROM customers
UNION ALL                -- 重複を残す（ソートしないので速い）
SELECT name FROM employees;
```

| 演算 | 意味 |
|---|---|
| `UNION` | 和集合（重複除去） |
| `UNION ALL` | 和集合（重複あり） |
| `INTERSECT` | 積集合（両方にある） |
| `EXCEPT`（Oracleは `MINUS`） | 差集合（左にだけある） |

### CTE（WITH句）

サブクエリに名前を付けて、上から順に読めるようにする。

```sql
WITH monthly_sales AS (
  SELECT DATE_TRUNC('month', o.ordered_at) AS month,
         SUM(oi.quantity * oi.unit_price) AS sales
  FROM orders o
  JOIN order_items oi ON oi.order_id = o.id
  WHERE o.status <> 'CANCELED'
  GROUP BY DATE_TRUNC('month', o.ordered_at)
)
SELECT * FROM monthly_sales WHERE sales >= 1000000 ORDER BY month;
```

> 入れ子のサブクエリが深くなったらCTEに書き換えると読みやすくなる。

### トランザクション

```sql
BEGIN;
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
COMMIT;      -- 確定（問題があれば ROLLBACK で取り消し）
```

ACID特性：**A**tomicity（原子性）、**C**onsistency（一貫性）、**I**solation（独立性）、**D**urability（永続性）

---

## 上級

### ウィンドウ関数

**行をまとめずに**、グループ内での順位・累計・前後の行との比較などを計算する。

```sql
関数() OVER (PARTITION BY グループ列 ORDER BY 並び順 [フレーム])
```

| | GROUP BY | ウィンドウ関数 |
|---|---|---|
| 結果の行数 | グループ数に**減る** | 元の行数のまま |
| 用途 | 集計 | 順位、累計、前後比較 |

#### 順位

```sql
SELECT name, category, price,
  ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS rn,
  RANK()       OVER (PARTITION BY category ORDER BY price DESC) AS rnk,
  DENSE_RANK() OVER (PARTITION BY category ORDER BY price DESC) AS drnk
FROM products;
```

| 価格 | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|
| 5000 | 1 | 1 | 1 |
| 3000 | 2 | 2 | 2 |
| 3000 | 3 | 2 | 2 |
| 1000 | 4 | **4** | **3** |

#### グループごとの上位N件（頻出）

```sql
-- カテゴリごとに価格上位3商品
SELECT * FROM (
  SELECT p.*,
         ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS rn
  FROM products p
) t
WHERE rn <= 3;
```

> ウィンドウ関数は `WHERE` で直接使えないので、サブクエリ（またはCTE）で包む。

#### 累計・移動平均

```sql
WITH daily AS (
  SELECT o.ordered_at AS day, SUM(oi.quantity * oi.unit_price) AS sales
  FROM orders o JOIN order_items oi ON oi.order_id = o.id
  GROUP BY o.ordered_at
)
SELECT day, sales,
  SUM(sales) OVER (ORDER BY day) AS cumulative_sales,                  -- 累計
  AVG(sales) OVER (ORDER BY day
                   ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS ma7,   -- 7日移動平均
  sales * 100.0 / SUM(sales) OVER () AS share_pct                      -- 全体に占める割合
FROM daily;
```

#### 前後の行との比較

```sql
SELECT day, sales,
  LAG(sales)  OVER (ORDER BY day) AS prev_sales,          -- 1行前
  LEAD(sales) OVER (ORDER BY day) AS next_sales,          -- 1行後
  sales - LAG(sales) OVER (ORDER BY day) AS diff          -- 前日比
FROM daily;
```

#### その他のウィンドウ関数

| 関数 | 用途 |
|---|---|
| `NTILE(n)` | n個のグループに等分（4分位など） |
| `FIRST_VALUE(col)` | フレーム内の最初の値 |
| `LAST_VALUE(col)` | フレーム内の最後の値 |
| `PERCENT_RANK()` / `CUME_DIST()` | 相対順位・累積分布 |

> ⚠️ `ORDER BY` 付きの `OVER` のデフォルトフレームは「先頭〜**現在行**」。
> そのため `LAST_VALUE` は「現在行の値」を返してしまう。全体の最後が欲しいときは
> `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` を指定する。

#### フレーム指定

```sql
ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW   -- 先頭〜現在行
ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING           -- 前後2行
ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING   -- 現在行〜末尾
```

`ROWS` は物理的な行数、`RANGE` は値の範囲（同じ値の行をまとめて扱う）。

### 再帰CTE（階層データ）

```sql
-- 社長（id=1）配下の全社員と階層の深さ
WITH RECURSIVE org AS (
  SELECT id, name, manager_id, 1 AS depth          -- 起点
  FROM employees
  WHERE id = 1
  UNION ALL
  SELECT e.id, e.name, e.manager_id, org.depth + 1 -- 繰り返し部分
  FROM employees e
  JOIN org ON e.manager_id = org.id
)
SELECT * FROM org ORDER BY depth;
```

```sql
-- 連番・日付の生成にも使える（1〜10）
WITH RECURSIVE nums AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 10
)
SELECT n FROM nums;
```

> Oracleは `RECURSIVE` を書かずに `WITH` だけで再帰できる（古い書き方は `CONNECT BY`）。
> 終了条件を書き忘れると無限ループになるので注意。

### UPSERT（あれば更新、なければ挿入）

```sql
-- PostgreSQL
INSERT INTO products (id, name, category, price)
VALUES (10, 'ノート', '文具', 200)
ON CONFLICT (id) DO UPDATE SET price = EXCLUDED.price;

-- MySQL
INSERT INTO products (id, name, category, price)
VALUES (10, 'ノート', '文具', 200)
ON DUPLICATE KEY UPDATE price = VALUES(price);
-- MySQL 8.0.19以降は行エイリアス（AS new ... price = new.price）が推奨

-- Oracle / 標準SQL
MERGE INTO products t
USING (SELECT 10 AS id, 'ノート' AS name, '文具' AS category, 200 AS price FROM dual) s
ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.price = s.price
WHEN NOT MATCHED THEN INSERT (id, name, category, price)
                      VALUES (s.id, s.name, s.category, s.price);
```

### 縦横変換（ピボット）

```sql
-- 縦（月×カテゴリの行）→ 横（カテゴリを列に）
SELECT
  DATE_TRUNC('month', o.ordered_at) AS month,
  SUM(CASE WHEN p.category = '書籍' THEN oi.quantity * oi.unit_price ELSE 0 END) AS books,
  SUM(CASE WHEN p.category = '文具' THEN oi.quantity * oi.unit_price ELSE 0 END) AS stationery
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
JOIN products p     ON p.id = oi.product_id
GROUP BY DATE_TRUNC('month', o.ordered_at);
```

> `CASE` + 集計関数ならDBを問わず書ける。Oracle・SQL Serverには `PIVOT` 構文もある。

### 連続した期間をまとめる（Gaps and Islands）

「何日連続でログインしたか」などの定番問題。

```sql
-- logins(user_id, login_date) から連続ログイン期間を求める（PostgreSQL）
WITH t AS (
  SELECT user_id, login_date,
         login_date - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY login_date))::int AS grp
  FROM (SELECT DISTINCT user_id, login_date FROM logins) d
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date, COUNT(*) AS days
FROM t
GROUP BY user_id, grp
ORDER BY user_id, start_date;
```

ポイント：連続した日付から連番を引くと、**連続している間は同じ値**になる。

| login_date | 連番 | 差（grp） |
|---|---|---|
| 11/01 | 1 | 10/31 |
| 11/02 | 2 | 10/31 |
| 11/03 | 3 | 10/31 |
| 11/05 | 4 | **11/01** ← 途切れた |

### 実行計画（EXPLAIN）

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 1;           -- 計画だけ表示
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 1;   -- 実際に実行して計測（PostgreSQL、MySQL 8.0.18以降）
```

見るポイント：

| 確認項目 | 悪いサイン |
|---|---|
| アクセス方法 | 大きいテーブルで全件走査（PostgreSQL：`Seq Scan`、MySQL：`type = ALL`） |
| 推定行数と実際の行数 | 大きくずれている → 統計情報が古い（`ANALYZE` を実行） |
| ソート | 大量データのソートがメモリに収まらずディスクを使っている |
| 結合方法 | 大きいテーブル同士のネステッドループ |

> ⚠️ `EXPLAIN ANALYZE` は**実際にSQLを実行する**。UPDATE/DELETEに使うときはトランザクション内で行い `ROLLBACK` する。

### ロック付き取得

```sql
BEGIN;
SELECT * FROM stocks WHERE product_id = 10 FOR UPDATE;          -- 行ロック
UPDATE stocks SET quantity = quantity - 1 WHERE product_id = 10;
COMMIT;

-- ロック済みの行を飛ばす（ジョブキューなど）
SELECT * FROM jobs WHERE status = 'WAITING'
ORDER BY id LIMIT 10
FOR UPDATE SKIP LOCKED;
```

### ビュー・インデックス

```sql
CREATE VIEW v_order_totals AS
SELECT order_id, SUM(quantity * unit_price) AS total
FROM order_items GROUP BY order_id;

CREATE INDEX idx_orders_customer_date ON orders (customer_id, ordered_at);
CREATE UNIQUE INDEX idx_customers_name ON customers (name);
```

---

## よく使う関数

### 文字列

| 処理 | 標準/PostgreSQL | MySQL | Oracle |
|---|---|---|---|
| 連結 | `a \|\| b` / `CONCAT(a, b)` | `CONCAT(a, b)` | `a \|\| b` |
| 長さ | `LENGTH(s)` / `CHAR_LENGTH(s)` | `CHAR_LENGTH(s)`（`LENGTH` はバイト数） | `LENGTH(s)` |
| 部分取得 | `SUBSTRING(s, 開始, 長さ)` | `SUBSTRING(s, 開始, 長さ)` | `SUBSTR(s, 開始, 長さ)` |
| 置換 | `REPLACE(s, 旧, 新)` | 同左 | 同左 |
| 前後の空白除去 | `TRIM(s)` | 同左 | 同左 |
| 大文字/小文字 | `UPPER(s)` / `LOWER(s)` | 同左 | 同左 |

### 数値

| 関数 | 意味 |
|---|---|
| `ROUND(x, n)` | 四捨五入（小数n桁） |
| `CEIL(x)` / `FLOOR(x)` | 切り上げ／切り捨て |
| `ABS(x)` | 絶対値 |
| `MOD(a, b)` | 余り |

> ⚠️ 整数同士の割り算は整数になるDBがある（PostgreSQLで `5 / 2 = 2`）。`5 * 1.0 / 2` や `CAST` で小数にする。

### 日付

| 処理 | PostgreSQL | MySQL | Oracle |
|---|---|---|---|
| 現在日時 | `CURRENT_TIMESTAMP` / `NOW()` | `CURRENT_TIMESTAMP` / `NOW()` | `CURRENT_TIMESTAMP` / `SYSDATE` |
| 今日 | `CURRENT_DATE` | `CURRENT_DATE` | `TRUNC(SYSDATE)` |
| 1日後 | `d + INTERVAL '1 day'` | `DATE_ADD(d, INTERVAL 1 DAY)` | `d + 1` |
| 月初に切り捨て | `DATE_TRUNC('month', d)` | `DATE_FORMAT(d, '%Y-%m-01')` | `TRUNC(d, 'MM')` |
| 年を取り出す | `EXTRACT(YEAR FROM d)` | `YEAR(d)` | `EXTRACT(YEAR FROM d)` |
| 書式化 | `TO_CHAR(d, 'YYYY/MM/DD')` | `DATE_FORMAT(d, '%Y/%m/%d')` | `TO_CHAR(d, 'YYYY/MM/DD')` |

### NULL関連・型変換

| 関数 | 意味 |
|---|---|
| `COALESCE(a, b, c)` | 最初のNULLでない値（標準。どのDBでも使える） |
| `NULLIF(a, b)` | a = b ならNULL（ゼロ除算回避：`x / NULLIF(y, 0)`） |
| `CAST(x AS 型)` | 型変換（標準） |
| `IFNULL` / `NVL` | MySQL / Oracle 版の COALESCE（2引数） |

---

## DB別の方言早見表

| 項目 | PostgreSQL | MySQL 8 | Oracle |
|---|---|---|---|
| 件数制限 | `LIMIT n OFFSET m` | `LIMIT n OFFSET m` | `OFFSET m ROWS FETCH FIRST n ROWS ONLY`（12c以降） |
| 自動採番 | `GENERATED ALWAYS AS IDENTITY` / `SERIAL` | `AUTO_INCREMENT` | `GENERATED AS IDENTITY`（12c以降）/ シーケンス |
| UPSERT | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `MERGE` |
| 文字列連結 | `\|\|` | `CONCAT()`（`\|\|` は既定でOR） | `\|\|` |
| 再帰CTE | `WITH RECURSIVE` | `WITH RECURSIVE` | `WITH`（`RECURSIVE` 不要） |
| 差集合 | `EXCEPT` | `EXCEPT`（8.0.31以降） | `MINUS` |
| FULL OUTER JOIN | ○ | ×（`UNION` で代替） | ○ |
| 大文字小文字を区別しない検索 | `ILIKE` | 照合順序次第（既定は区別しない） | `UPPER()` で揃える |
| ダミー表 | 不要（`SELECT 1`） | 不要 | `FROM dual` |
| 既定の分離レベル | READ COMMITTED | REPEATABLE READ | READ COMMITTED |
| DDLのロールバック | 可能 | 不可（暗黙コミット） | 不可（暗黙コミット） |
| 空文字とNULL | 別物 | 別物 | **空文字はNULLとして扱われる** |

---

## 逆引き：こういうときはこう書く

| やりたいこと | 書き方 |
|---|---|
| 重複している値を探す | `SELECT email, COUNT(*) FROM t GROUP BY email HAVING COUNT(*) > 1` |
| 重複を1件だけ残して消す | `ROW_NUMBER() OVER (PARTITION BY 重複キー ORDER BY id)` で `rn > 1` を削除 |
| グループごとの最新1件 | `ROW_NUMBER() OVER (PARTITION BY グループ ORDER BY 日時 DESC)` で `rn = 1` |
| グループごとの上位N件 | 同上で `rn <= N` |
| 2番目に大きい値 | `DENSE_RANK()` で `= 2`（または `ORDER BY ... DESC OFFSET 1 LIMIT 1`） |
| 関連データがない行 | `NOT EXISTS` または `LEFT JOIN ... WHERE 右.id IS NULL` |
| 両方のテーブルにある行 | `EXISTS` または `INTERSECT` |
| 累計 | `SUM(x) OVER (ORDER BY 日付)` |
| 前月比・前日比 | `x - LAG(x) OVER (ORDER BY 期間)` |
| 構成比 | `x * 100.0 / SUM(x) OVER ()` |
| 条件ごとの件数を1行で | `COUNT(CASE WHEN 条件 THEN 1 END)` |
| 縦持ち→横持ち | `SUM(CASE WHEN 区分 = 'A' THEN 値 END)` を区分の数だけ並べる |
| 階層（親子）をたどる | 再帰CTE |
| 連番・日付の一覧を作る | 再帰CTE（PostgreSQLは `generate_series()`） |
| 売上のない日も0で表示 | 日付一覧を作って `LEFT JOIN` し `COALESCE(sales, 0)` |
| 連続期間をまとめる | 日付 − `ROW_NUMBER()` でグループ化（Gaps and Islands） |
| ゼロ除算を避ける | `a / NULLIF(b, 0)` |
| 別テーブルの値で更新 | PostgreSQL：`UPDATE t SET ... FROM s WHERE t.id = s.id` ／ MySQL：`UPDATE t JOIN s ON ... SET ...` |

---

## レベル別の習得チェック

### 🔰 初級

- [ ] `SELECT` / `WHERE` / `ORDER BY` / `LIMIT` で必要なデータを取り出せる
- [ ] `INSERT` / `UPDATE` / `DELETE` を `WHERE` 付きで安全に実行できる
- [ ] `NULL` の判定に `IS NULL` を使う理由を説明できる
- [ ] `AND` と `OR` を混ぜるときにかっこを付けられる
- [ ] 主キー・NOT NULL・UNIQUE・外部キーの役割を説明できる

### 📘 中級

- [ ] `INNER JOIN` と `LEFT JOIN` の違いを説明し、使い分けられる
- [ ] `LEFT JOIN` の条件を `ON` と `WHERE` のどちらに書くか判断できる
- [ ] `GROUP BY` と `HAVING` で集計できる。`WHERE` との違いを説明できる
- [ ] SQLの実行順序を説明できる
- [ ] サブクエリ・`EXISTS`・`CASE` 式を使える
- [ ] `NOT IN` とNULLの罠を説明できる
- [ ] CTE（`WITH`）で長いSQLを整理できる
- [ ] トランザクションとACIDを説明できる

### 🚀 上級

- [ ] ウィンドウ関数で順位・累計・移動平均・前後比較が書ける
- [ ] グループごとの上位N件を書ける
- [ ] 再帰CTEで階層データを扱える
- [ ] `EXPLAIN` で実行計画を読み、インデックスを設計できる
- [ ] 分離レベルとロック（楽観／悲観）を使い分けられる
- [ ] Gaps and Islandsなどの定番問題を集合の考え方で解ける
- [ ] DBごとの方言の違いを理解し、移行時の注意点を挙げられる
- [ ] N+1やSQLアンチパターンをレビューで指摘できる（→ [db-pitfalls.md](./db-pitfalls.md)）

---

## 参考

- ミック『達人に学ぶSQL徹底指南書』（翔泳社）
- ミック『SQL 第2版 ゼロからはじめるデータベース操作』（翔泳社）
- 各DBの公式ドキュメント（PostgreSQL / MySQL / Oracle）
