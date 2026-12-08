# Finder / Query をTDDで共通化する

## Step 1: 同じ処理が他のModelでも必要になるテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../app/models/post'

class FinderQueryTest < Minitest::Test
  def setup
    Post.db.execute 'DROP TABLE IF EXISTS posts'

    Post.db.execute <<~SQL
      CREATE TABLE posts (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT,
        body TEXT
      );
    SQL
  end

  def test_get_all_posts
    seed_posts([
      {id: 1, title: 'Title1', boby: 'Body1'},
      {id: 2, title: 'Title2', body: 'Body1'}
    ])

    assert_equal ['Title1', 'Title2'], Post.all.map(&:title)
  end

  private

  def seed_posts(posts)
    posts.each do |post|
      Post.db.execute <<~SQL, post.values_at(:id, :title, :body)
        INSERT INTO posts (id, title, body)
        VALUES (?, ?, ?)
      SQL
    end
  end
end
```

```
test/finder_query_test.rb:2:in 'Kernel#require_relative': cannot load such file -- /home/maimu/Documents/Source/github.com/speee/training-web-app/work/app/models/post (LoadError)
	from test/finder_query_test.rb:2:in '<main>'
```

## Step 2: Postモデルを最小実装で動かす（GREEN）

```ruby
require 'sqlite3'

class Post
  class RecordNotFound < StandardError; end

  def self.db
    @db ||= SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }
  end

  def self.all
    db.execute('SELECT * FROM posts').map { new(it) }
  end

  def initialize(row)
    @id    = row['id']
    @title = row['title']
    @body  = row['body']
  end

  attr_reader :id, :title, :body
end
```

```
# Running:

.

Finished in 0.095786s, 10.4400 runs/s, 10.4400 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

## Step 3: 重複を明確にする

initialize のインスタンス変数以外すべて共通している。

## Step 4: 共通化したいというテストを書く（RED）

```ruby
# test/finder_query_test.rb

require_relative 'test_helper'
require_relative '../app/models/post'
require_relative '../app/models/5_4_user'

class FinderQueryTest < Minitest::Test
  def setup
    # ...

    User2.db.execute 'DROP TABLE IF EXISTS users'

    User2.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      );
    SQL
  end

  # ...

  def test_get_all_users
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ])

    assert_equal ['Alice', 'Bob'], User2.all.map(&:name)
  end

  def test_get_single_post
    seed_posts([
      {id: 1, title: 'Title1', boby: 'Body1'}
    ])

    assert_equal 'Title1', Post.find(1).title
  end

  def test_get_single_user
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    assert_equal 'Alice', User2.find(1).name
  end

  private

  # ...

  def seed_users(users)
    users.each do |user|
      User2.db.execute <<~SQL, user.values_at(:id, :name, :email)
        INSERT INTO users (id, name, email)
        VALUES (?, ?, ?)
      SQL
    end
  end
end
```

```
# Running:

..E.

Finished in 0.403684s, 9.9087 runs/s, 7.4316 assertions/s.

  1) Error:
FinderQueryTest#test_get_single_post:
NoMethodError: undefined method 'find' for class Post
    test/finder_query_test.rb:51:in 'FinderQueryTest#test_get_single_post'

4 runs, 3 assertions, 0 failures, 1 errors, 0 skips
```

## Step 5: 最小の共通化を実装する（GREEN）

```ruby
# app/models/model_base.rb

require 'sqlite3'

class ModelBase
  class RecordNotFound < StandardError; end

  def self.db
    @db ||= SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }
  end

  def self.all
    db.execute("SELECT * FROM #{quoted_table_name}").map { new(it) }
  end

  def self.find(id)
    if row = db.get_first_row("SELECT * FROM #{quoted_table_name} WHERE id = ?", id)
      new(row)
    else
      raise RecordNotFound
    end
  end

  def self.quoted_table_name
    "\"#{self::TABLE.gsub('"', '""')}\""
  end
end

# app/models/post.rb

require_relative 'model_base'

class Post < ModelBase
  TABLE = 'posts'

  def initialize(row)
    @id    = row['id']
    @title = row['title']
    @body  = row['body']
  end

  attr_reader :id, :title, :body
end

# app/models/5_4_user.rb

require_relative 'model_base'

class User2 < ModelBase
  TABLE = 'users'

  def initialize(row)
    @id    = row['id']
    @name  = row['name']
    @email = row['email']
  end

  attr_reader :id, :name, :email
end
```

```
# Running:

....

Finished in 0.382866s, 10.4475 runs/s, 10.4475 assertions/s.

4 runs, 4 assertions, 0 failures, 0 errors, 0 skips
```

## Step 6: テーブル名の違いに対応する（RED）

対応済み

## Step 7: テーブル名の扱いを実装する（GREEN）

対応済み

## Step 8: where を使いたいというテストを書く（RED）

```ruby
class FinderQueryTest < Minitest::Test
  def test_where
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ])

    assert_equal ['Alice'], User2.where(name: 'Alice', email: 'alice@example.com')
  end
end
```

```
# Running:

....E

Finished in 0.472321s, 10.5860 runs/s, 8.4688 assertions/s.

  1) Error:
FinderQueryTest#test_where:
NoMethodError: undefined method 'where' for class User2
    test/finder_query_test.rb:68:in 'FinderQueryTest#test_where'

5 runs, 4 assertions, 0 failures, 1 errors, 0 skips
```

## Step 9: where を最小実装する（GREEN）

```ruby
class ModelBase
  def self.where(**conditions)
    placeholders = conditions.map {|k, _|
      obj = new('_')

      next unless obj.respond_to?(k)

      "#{k} = ?"
    }.join(' AND ')

    db.execute("SELECT * FROM #{quoted_table_name} WHERE #{placeholders}", conditions.values).map { new(it) }
  end
end
```

```
# Running:

.....

Finished in 0.478135s, 10.4573 runs/s, 10.4573 assertions/s.

5 runs, 5 assertions, 0 failures, 0 errors, 0 skips
```

## Step 10: all / find / where の共通点を整理する

SQLを組み立ててレコードを取得している
取得したレコードをオブジェクトに変換している

## Step 11: Finder処理を整理する（REFACTOR）

```ruby
require 'sqlite3'

class ModelBase
  class RecordNotFound < StandardError; end
  class StatementInvalid < StandardError; end

  class << self
    # ...

    def where(**conditions)
      placeholders = conditions.map {|k, _|
        "#{k} = ?"
      }.join(' AND ')

      if conditions.keys.all? { self::COLUMNS.include?(it) }
        db.execute("SELECT * FROM #{quoted_table_name} WHERE #{placeholders}", conditions.values).map { new(it) }
      else
        raise StatementInvalid
      end
    end

    # ...
  end

  def initialize(row)
    self.class::COLUMNS.each do |col|
      instance_variable_set "@#{col}", row[col.to_s]

      next if self.class.method_defined?(col)

      self.class.define_method(col) { instance_variable_get "@#{col}" }
    end
  end
end
```

## Step 12: APIの自然さを確認する

### User.all は自然か？

はい

### User.where は直感的か？

直感的かというと微妙

### User.find は一貫しているか？

はい

## Step 13: 「Query」という概念に気づく

SQLの部分をQueryクラスにできそうという感じたが、まだ具体的にどういう実装にできるかは考えられていない

## 提出物

### テストコード

```ruby
require_relative 'test_helper'
require_relative '../app/models/post'
require_relative '../app/models/5_4_user'

class FinderQueryTest < Minitest::Test
  def setup
    Post.db.execute 'DROP TABLE IF EXISTS posts'

    Post.db.execute <<~SQL
      CREATE TABLE posts (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT,
        body TEXT
      );
    SQL

    User2.db.execute 'DROP TABLE IF EXISTS users'

    User2.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      );
    SQL
  end

  def test_get_all_posts
    seed_posts([
      {id: 1, title: 'Title1', body: 'Body1'},
      {id: 2, title: 'Title2', body: 'Body1'}
    ])

    assert_equal ['Title1', 'Title2'], Post.all.map(&:title)
  end

  def test_get_all_users
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ])

    assert_equal ['Alice', 'Bob'], User2.all.map(&:name)
  end

  def test_get_single_post
    seed_posts([
      {id: 1, title: 'Title1', body: 'Body1'}
    ])

    assert_equal 'Title1', Post.find(1).title
  end

  def test_get_single_user
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    assert_equal 'Alice', User2.find(1).name
  end

  def test_where
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ])

    assert_equal ['Alice'], User2.where(name: 'Alice', email: 'alice@example.com').map(&:name)
  end

  def test_where_with_invalid_statement
    assert_raises ModelBase::StatementInvalid do
      User2.where(foo: 'Alice')
    end
  end

  private

  def seed_posts(posts)
    posts.each do |post|
      Post.db.execute <<~SQL, post.values_at(:id, :title, :body)
        INSERT INTO posts (id, title, body)
        VALUES (?, ?, ?)
      SQL
    end
  end

  def seed_users(users)
    users.each do |user|
      User2.db.execute <<~SQL, user.values_at(:id, :name, :email)
        INSERT INTO users (id, name, email)
        VALUES (?, ?, ?)
      SQL
    end
  end
end
```

### 実装コード

```ruby
# app/models/model_base.rb

require 'sqlite3'

class ModelBase
  class RecordNotFound < StandardError; end
  class ColumnInvalid < StandardError; end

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
    end

    def column_names = @column_names

    def db
      @db ||= SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }
    end

    def all
      db.execute("SELECT * FROM #{quoted_table_name}").map { new(it) }
    end

    def find(id)
      if row = db.get_first_row("SELECT * FROM #{quoted_table_name} WHERE id = ?", id)
        new(row)
      else
        raise RecordNotFound
      end
    end

    def where(**conditions)
      placeholders = conditions.keys.map {|k|
        raise ColumnInvalid unless column_names.include?(k.to_s)

        "#{quote(k.to_s)} = ?"
      }.join(' AND ')

      db.execute("SELECT * FROM #{quoted_table_name} WHERE #{placeholders}", conditions.values).map { new(it) }
    end

    def quote(name)
      %("#{name.gsub('"', '""')}")
    end

    def quoted_table_name
      quote(self::TABLE_NAME)
    end
  end

  def initialize(row)
    @attrs = row.slice(*self.class.column_names)
  end
end

# app/models/5_4_user_3.rb

require_relative 'model_base'

class User3 < ModelBase
  TABLE_NAME = 'users'

  column :id
  column :name
  column :email
end

# app/models/5_4_user.rb

require_relative 'model_base'
require_relative '5_4_user_3'

class User2 < User3
end

# app/models/post.rb

require_relative 'model_base'

class Post < ModelBase
  TABLE = 'posts'

  column :id
  column :title
  column :body
end
```

## 設計メモ

### なぜ共通化が必要になったか

モデルが増えるとモデルごとにSQLを書く必要がある実装になっていたため

### 何を共通化したか

- DBの接続
- データを取得するためのメソッド
- initializeとゲッターメソッドの定義

### 何をModel固有に残したか

モデルと対応するテーブル名とカラム名

### ORMの「Query」とは何か

SQLのクエリをオブジェクトにしたもの（まだ対応していない）
