# 永続化（Create / Save / Update / Delete）をTDDで実装する

## Step 1: 新規レコードを作成したいというテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../app/models/model_base'
require_relative '../app/models/5_6_user'

class PersistenceTest < Minitest::Test
  def setup
    User4.db.execute 'DROP TABLE IF EXISTS users'

    User4.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      )
    SQL
  end

  def test_create
    User4.create name: 'Alice'

    assert_equal 'Alice', User4.db.get_first_value('SELECT name FROM users')
  end
end
```

```
# Running:

E

Finished in 0.040781s, 24.5215 runs/s, 0.0000 assertions/s.

  1) Error:
PersistenceTest#test_create:
NoMethodError: undefined method 'create' for class User4
    test/persistence_test.rb:19:in 'PersistenceTest#test_create'

1 runs, 0 assertions, 0 failures, 1 errors, 0 skips
```

## Step 2: INSERTを最小実装する（GREEN）

```ruby
# app/models/model_base.rb

class ModelBase
  class << self
    # ...

    def create(**attrs)
      placeholders = Array.new(attrs.length, '?').join(', ')

      columns = attrs.keys.map {|k|
        raise ColumnInvalid unless column_names.include?(k.to_s)

        "#{quote(k.to_s)}"
      }.join(', ')

      db.execute <<~SQL, attrs.values
        INSERT INTO #{quoted_table_name} (#{columns})
        VALUES (#{placeholders})
      SQL
    end

    # ...
  end
end
```

```
# Running:

.

Finished in 0.076682s, 13.0408 runs/s, 13.0408 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

## Step 3: オブジェクトとDBのズレに気づく

```ruby
class PersistenceTest < Minitest::Test
  # ...

  def test_create
    user = User4.create(name: 'Alice')

    assert_equal 'Alice', User4.find(user.id).name
  end
end
```

```ruby
class ModelBase
  class << self
    def create(**attrs)
      placeholders = Array.new(attrs.length, '?').join(', ')

      columns = attrs.keys.map {|k|
        raise ColumnInvalid unless column_names.include?(k.to_s)

        "#{quote(k.to_s)}"
      }.join(', ')

      new(db.get_first_row(<<~SQL, attrs.values))
        INSERT INTO #{quoted_table_name} (#{columns})
        VALUES (#{placeholders})
        RETURNING *
      SQL
    end
  end
end
```

今までは保存した値を捨てていたが、保存した結果をモデルのインスタンスとして返すようにした

## Step 4: save を使いたいというテストを書く（RED）

```ruby
class PersistenceTest < Minitest::Test
  # ...

  def test_save
    user = User4.new(name: 'Alice')

    assert user.save
    assert_equal 'Alice', User4.find(user.id).name
  end
end
```

```
.E

Finished in 0.116662s, 17.1435 runs/s, 8.5718 assertions/s.

  1) Error:
PersistenceTest#test_save:
NoMethodError: undefined method 'save' for an instance of User4
    test/persistence_test.rb:27:in 'PersistenceTest#test_save'

2 runs, 1 assertions, 0 failures, 1 errors, 0 skips
```

## Step 5: save（INSERT）を実装する（GREEN）

```ruby
class ModelBase
  # ...
  class << self
    # ...

    def column(name)
      name = name.to_sym

      column_names << name

      define_method name do
        @attrs[name]
      end
    end

    # ...

    def create(**attrs)
      record = new(**attrs)

      record.save
      record
    end

    # ...
  end

  def initialize(row)
    @attrs = row.transform_keys(&:to_sym).slice(*self.class.column_names)
  end

  def save
    placeholders = Array.new(@attrs.length, '?').join(', ')

    columns = @attrs.keys.map {|k|
      raise ColumnInvalid unless self.class.column_names.include?(k)

      self.class.quote(k.to_s)
    }.join(', ')

    @attrs = self.class.db.get_first_row(<<~SQL, @attrs.values).transform_keys(&:to_sym)
      INSERT INTO #{self.class.quoted_table_name} (#{columns})
      VALUES (#{placeholders})
      RETURNING *
    SQL

    true
  end
end
```

```
# Running:

..

Finished in 0.112299s, 17.8096 runs/s, 26.7143 assertions/s.

2 runs, 3 assertions, 0 failures, 0 errors, 0 skips
```

## Step 6: 既存レコードを更新したいというテストを書く（RED）

```ruby
class PersistenceTest < Minitest::Test
  # ...

  def test_update
    seed_users [{id: 1, name: 'Alice', email: 'alice@email.com'}]

    user = User4.find(1)

    user.email = 'update@email.com'

    assert user.save

    assert_equal 'update@email.com', User4.find(1).email
  end

  private

  def seed_users(users)
    users.each do |user|
      User4.db.execute <<~SQL, user.values
        INSERT INTO users ('id', 'name', 'email')
        VALUES(?, ?, ?)
      SQL
    end
  end
end
```

```
# Running:

E..

Finished in 0.279971s, 10.7154 runs/s, 10.7154 assertions/s.

  1) Error:
PersistenceTest#test_update:
NoMethodError: undefined method 'email=' for an instance of User4
    test/persistence_test.rb:36:in 'PersistenceTest#test_update'

3 runs, 3 assertions, 0 failures, 1 errors, 0 skips
```

## Step 7: UPDATEを最小実装する（GREEN）

```ruby
require 'sqlite3'

class ModelBase
  # ...

  class << self
    # ...

    def column(name)
      name = name.to_sym

      column_names << name

      define_method name do
        @attrs[name]
      end

      define_method "#{name}=" do |v|
        @attrs[name] = v
      end
    end

    # ...

    def all
      db.execute("SELECT * FROM #{quoted_table_name}").map {
        record = new(it)

        record.new_record = false

        record
      }
    end

    def find(id)
      if row = db.get_first_row("SELECT * FROM #{quoted_table_name} WHERE id = ?", id)
        record = new(row)

        record.new_record = false

        record
      else
        raise RecordNotFound
      end
    end

    def where(**conditions)
      placeholders = conditions.keys.map {|k|
        raise ColumnInvalid unless column_names.include?(k)

        "#{quote(k.to_s)} = ?"
      }.join(' AND ')

      db.execute("SELECT * FROM #{quoted_table_name} WHERE #{placeholders}", conditions.values).map {
        record = new(it)

        record.new_record = false

        record
      }
    end

    # ...
  end

  def initialize(row)
    @attrs      = row.transform_keys(&:to_sym).slice(*self.class.column_names)
    @new_record = true
  end

  def new_record?
    @new_record
  end

  def new_record=(value)
    @new_record = value
  end

  def save
    if new_record?
      placeholders = Array.new(@attrs.length, '?').join(', ')

      columns = @attrs.keys.map {|k|
        self.class.quote(k.to_s)
      }.join(', ')

      @attrs = self.class.db.get_first_row(<<~SQL, @attrs.values).transform_keys(&:to_sym)
        INSERT INTO #{self.class.quoted_table_name} (#{columns})
        VALUES (#{placeholders})
        RETURNING *
      SQL

      self.new_record = false
    else
      assignments = @attrs.keys.map {|k|
        "#{self.class.quote(k.to_s)} = ?"
      }.join(', ')

      @attrs = self.class.db.get_first_row(<<~SQL, @attrs.values).transform_keys(&:to_sym)
        UPDATE #{self.class.quoted_table_name}
        SET #{assignments}
        RETURNING *
      SQL
    end

    true
  end
end
```

## Step 8: saveが2つの責務を持つことに気づく

save 内で新規作成と更新を行っている

## Step 9: 状態判定のテストを書く（RED）

対応済み

## Step 10: 状態による分岐を実装する（GREEN）

対応済み

## Step 11: destroy を使いたいというテストを書く（RED）

```ruby
  def test_destroy
    seed_users [{id: 1, name: 'Alice', email: 'alice@email.com'}]

    user = User4.find(1)

    user.destroy

    assert_raises RecordNotFound do
      User4.find 1
    end
  end
```

```
# Running:

...E

Finished in 0.220021s, 18.1801 runs/s, 22.7251 assertions/s.

  1) Error:
PersistenceTest#test_destroy:
NoMethodError: undefined method 'destroy' for an instance of User4
    test/persistence_test.rb:48:in 'PersistenceTest#test_destroy'

4 runs, 5 assertions, 0 failures, 1 errors, 0 skips
```

## Step 12: DELETEを実装する（GREEN）

```ruby
  def destroy
    record = self.class.db.execute <<~SQL, id
      DELETE FROM #{self.class.quoted_table_name}
      WHERE id = ?
      RETURNING *
    SQL

    remove_instance_variable :@attrs
    remove_instance_variable :@new_record

    freeze
    record
  end
```

```
# Running:

....

Finished in 0.246334s, 16.2381 runs/s, 24.3572 assertions/s.

4 runs, 6 assertions, 0 failures, 0 errors, 0 skips
```

## Step 13: オブジェクト状態の扱いを考える

- destroy 後のオブジェクトはDBのデータとは違って削除されない
- save 後のオブジェクトはインスタンス変数の値を書き換え可能で再度saveしないとDBには保存されない

## Step 14: 最小限の整理を行う（REFACTOR）

ここまでのステップで最小限の整理はできているはず・・・

## Step 15: 「永続化とは何か」を言語化する

### saveは何をしているのか

new_record のフラグを元にデータの新規作成または更新を行う。

### insertとupdateの違い

insert はデータの新規作成
update は既存データの更新

### なぜ状態管理が必要か

新規か既存かを判断するため。

### ORMの難しさはどこにあるか

新規・既存のどの状態にあるかを判断してオブジェクトを扱う必要がある部分。

## 提出物

### テストコード

```ruby
require_relative 'test_helper'
require_relative '../app/models/5_6_user'

class PersistenceTest < Minitest::Test
  def setup
    User4.db.execute 'DROP TABLE IF EXISTS users'

    User4.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      )
    SQL
  end

  def test_unknown_key
    assert_raises ArgumentError do
      User4.new foo: 'foo'
    end
  end

  def test_create
    user = User4.create(name: 'Alice')

    assert_equal 'Alice', User4.find(user.id).name
  end

  def test_save
    user = User4.new(id: 1, name: 'Alice')

    assert user.save
    assert_equal 'Alice', User4.find(user.id).name
  end

  def test_update
    seed_users [
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ]

    user       = User4.find(1)
    user.email = 'update@example.com'

    assert user.save

    assert_equal 'update@example.com', User4.find(1).email
    assert_equal 'bob@example.com', User4.find(2).email
  end

  def test_destroy
    seed_users [id: 1, name: 'Alice', email: 'alice@example.com']

    user = User4.find(1)

    user.destroy

    assert_raises BaseModel::RecordNotFound do
      User4.find 1
    end
  end

  private

  def seed_users(users)
    users.each do |user|
      User4.db.execute <<~SQL, user.values
        INSERT INTO users (#{user.keys.map(&:to_s).join(', ')})
        VALUES(?, ?, ?)
      SQL
    end
  end
end
```

### 実装コード

```ruby
# app/models/base_model.rb

require 'forwardable'
require 'sqlite3'

class BaseModel
  extend Forwardable

  def_delegators 'self.class', :db, :column_names, :quoted_table_name, :quote_column_name

  class RecordNotFound < StandardError; end

  @column_names = []

  class << self
    def inherited(subclass)
      subclass.instance_variable_set :@column_names, @column_names.dup
    end

    def column(name)
      name = name.to_s

      column_names << name

      define_method name do
        @attrs[name]
      end

      define_method "#{name}=" do |v|
        @attrs[name] = v
      end
    end

    def column_names = @column_names

    def db
      @db ||= SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }
    end

    def create(**attrs)
      new(**attrs).tap(&:save)
    end

    def all
      db.execute("SELECT * FROM #{quoted_table_name}").map {
        build_from_row(it)
      }
    end

    def find(id)
      if row = db.get_first_row("SELECT * FROM #{quoted_table_name} WHERE id = ?", id)
        build_from_row(row)
      else
        raise RecordNotFound
      end
    end

    def where(**conditions)
      placeholders = conditions.keys.map {|k|
        "#{quote_column_name(k)} = ?"
      }.join(' AND ')

      db.execute("SELECT * FROM #{quoted_table_name} WHERE #{placeholders}", conditions.values).map {
        build_from_row(it)
      }
    end

    def quote(name)
      %("#{name.gsub('"', '""')}")
    end

    def quoted_table_name
      quote(self::TABLE_NAME)
    end

    def quote_column_name(column)
      column = column.to_s

      raise ArgumentError unless column_names.include?(column)

      quote(column)
    end

    def build_from_row(row)
      new(**row.transform_keys(&:to_sym)).tap(&:persisted!)
    end
  end

  def initialize(**attrs)
    attrs        = attrs.transform_keys(&:to_s)
    unknown_keys = attrs.keys - column_names

    raise ArgumentError, "Unknown attributes: #{unknown_keys.join(', ')}" unless unknown_keys.empty?

    @attrs     = attrs
    @persisted = false
  end

  def persisted!
    @persisted = true
  end

  def save
    quoted_column_names = column_names.map { quote_column_name(it) }.join(', ')

    if @persisted
      attrs = @attrs.except('id')

      assignments = attrs.keys.map {|k|
        "#{quote_column_name(k)} = ?"
      }.join(', ')

      @attrs = db.get_first_row(<<~SQL, [*attrs.values, id:])
        UPDATE #{quoted_table_name}
        SET #{assignments}
        WHERE id = :id
        RETURNING #{quoted_column_names}
      SQL
    else
      placeholders = Array.new(@attrs.length, '?').join(', ')

      columns = @attrs.keys.map {|k|
        quote_column_name(k)
      }.join(', ')

      @attrs = db.get_first_row(<<~SQL, @attrs.values)
        INSERT INTO #{quoted_table_name} (#{columns})
        VALUES (#{placeholders})
        RETURNING #{quoted_column_names}
      SQL

      persisted!
    end

    true
  end

  def destroy
    db.execute <<~SQL, id
      DELETE FROM #{quoted_table_name}
      WHERE id = ?
    SQL
  end
end

# app/models/5_6_user.rb

require_relative 'base_model'

class User4 < BaseModel
  TABLE_NAME = 'users'

  column :id
  column :name
  column :email
end
```

### 設計メモ

#### saveは何をしているか

Step15で回答済み

#### なぜ状態管理が必要か

Step15で回答済み

#### ORMの難しさはどこか

Step15で回答済み

#### 今の実装の限界は何か

分かりません。
