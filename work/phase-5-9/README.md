# ORMの限界とActiveRecordの理解

## Step 1: 自作ORMの機能一覧を整理する

### できること

- all
- find
- where
- save
- create
- destroy
- validate_presence_of
- validate_length_of

### できないこと

「できること」に書いたこと以外はできない

- updateメソッドがない
- 現在は更新の必要がないカラムも一緒に更新している

## Step 2: 「簡単なはずなのに難しいこと」を探す

簡単かは一概には分からないけれど

- JOIN できるようにする
- 更新が必要なカラムだけをUPDATEする
- 一意であることを検証するバリデーション
- 関連を定義する

## Step 3: N+1問題を理解する

10人いるUserをすべて取得後にUserと関連を持つPostを検索すると11回分のクエリが発行される。
Userが増えるごとにクエリの発行回数も増えるためパフォーマンスに影響がでる。

## Step 4: Transactionの必要性を考える

- Userの一括登録
- UserとPostを同時に更新

などをやりたいときは今の実装でもTransactionがないと不整合なデータが作成されてしまう。

## Step 5: ActiveRecordのコードを読む

- 自作ORMのBaseModelに該当するのが `lib/active_record/base.rb`
- find メソッドの中で呼ばれている find_with_ids が条件に応じて結果を返している
- where メソッドは `lib/active_record/relation/query_method.rb` に定義されている
  - 内部で where! メソッドを呼んでいて、その中で build_where_clause メソッドが呼ばれている
  - build_where_clause メソッド内で引数のクラスに応じて条件式を組み立てている
- save メソッドは `lib/active_record/persistance.rb` に定義されている
  - 内部で create_or_updateメソッドを呼んでいる
    - new_reord? で新規作成か更新かを判定している


  - new_reord? で新規作成か更新かを判定している

  - new_reord? で新規作成か更新かを判定している

### なぜ複雑なのか？

フレームワークとしての柔軟性を実現した結果なのではと考えたが、分からないです。

## Step 6: 自作ORMとActiveRecordを比較する

| 観点 | 自作ORM | ActiveRecord |
|---|---|---|
| 機能数 | 少ない | とても多い |
| 柔軟性 | ない | できることが多い |
| 学習コスト | 低 | 高 |
| 可読性 | ？ | 難しい |
| パフォーマンス | 考えられてない | 考えられている |


## Step 7: ORMのトレードオフを理解する

### ORMは何を解決しているか？

- SQL を書かなくて済む
- オブジェクト化してアプリケーションレイヤーで扱いやすくしてくれる

### トレードオフ

- 裏で発行されるクエリを意識しないといけない
- ORMのおかげで考えなくて済んでいる部分への理解が浅くなる
- N+1問題

## Step 8: 「ORMを使うべきか？」を考える

使うべきと断言はできない。
Rails のように ORM のおかげで開発効率があがる場合にトレードオフを理解したうえで活用する。

- Rails を使っているならば Active Record はとても便利
- 素の Ruby で実装している場合は ORM を使わず、生SQLを書くこともある

## Step 9: フレームワークの価値を再定義する

### Rails は何を提供しているのか

アプリケーション開発をスムーズに進めるための機能と規約

- ルーティング
- Active Record
- Controller
- Model
- View

自分たちでゼロから用意しようとするとアプリケーション開発以前の段階で難しいことがたくさん出てくるが、それらを Rails が引き受けて開発者が集中するべきところに注力できるようにしてくれている。
