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
