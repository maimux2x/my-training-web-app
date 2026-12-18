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
