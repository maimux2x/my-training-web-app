# バリデーションとモデル責務をTDDで設計する

## Step 1: 不正なデータを保存したくないというテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../app/models/5_6_user'

class ValidationTest < Minitest::Test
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

  def test_can_not_save_invalid_value
    user = User4.new(name: nil)

    refute user.save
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

```
# Running:

F

Finished in 0.061520s, 16.2550 runs/s, 16.2550 assertions/s.

  1) Failure:
ValidationTest#test_can_not_save_invalid_value [test/validation_test.rb:20]:
Expected true to not be truthy.

1 runs, 1 assertions, 1 failures, 0 errors, 0 skips
```

## Step 2: saveの戻り値を制御する（GREEN）

```ruby
# test/validation_test.rb

  def test_can_not_save_invalid_value
    user1 = User4.new(name: nil)
    user2 = User4.new(name: '')

    refute user1.save
    refute user2.save
  end

# app/models/base_model.b

require 'forwardable'
require 'sqlite3'

class BaseModel
  # ...

  def save
    quoted_column_names = column_names.map { quote_column_name(it) }.join(', ')

    return false if name.nil? || name.empty?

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

    # ...
end
```

```
# Running:

.

Finished in 0.044995s, 22.2246 runs/s, 22.2246 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

## Step 3: エラー情報を持ちたいというテストを書く（RED）

```ruby

```ruby
 def test_errors
   user = User4.new(name: nil)

   refute user.save
   refute user.save

   assert_equal ['User name must be presence'], user.errors

   user.name = 'Alice'

   assert user.save
   assert_equal [], user.errors
 end
```

```
# Running:

E.

Finished in 0.081904s, 24.4189 runs/s, 36.6284 assertions/s.

  1) Error:
ValidationTest#test_errors:
NoMethodError: undefined method 'errors' for an instance of User4
    test/validation_test.rb:29:in 'ValidationTest#test_errors'

2 runs, 3 assertions, 0 failures, 1 errors, 0 skips
```

## Step 4: errors を最小実装する（GREEN）

```ruby
class BaseModel
  def save
    quoted_column_names = column_names.map { quote_column_name(it) }.join(', ')

    @errors = []

    if name.nil? || name.empty?
      @errors << 'User name must be presence'

      return false
    end

    # ...
  end
end
```

```
# Running:

..

Finished in 0.150806s, 13.2621 runs/s, 46.4173 assertions/s.

2 runs, 7 assertions, 0 failures, 0 errors, 0 skips
```

## Step 5: バリデーションを分離したいというテストを書く（RED）

既存のテストが通ればOK

## Step 6: validate の仕組みを導入する（GREEN）

```ruby
class BaseModel
  def save
    quoted_column_names = column_names.map { quote_column_name(it) }.join(', ')

    @errors = []

    validate_presence :name

    return false unless @errors.empty?

    # ...
  end

  # ...

  private

  def validate_presence(key)
    value = __send__(key)

    @errors << "#{self.class} #{key} must be presence" if value.nil? || value.empty?
  end
end
```

```
# Running:

..

Finished in 0.086294s, 23.1767 runs/s, 81.1184 assertions/s.

2 runs, 7 assertions, 0 failures, 0 errors, 0 skips
```

## Step 7: 複数バリデーションを扱うテストを書く（RED）

```ruby
  def test_multiple_validation
    user = User4.new(name: nil, email: '')

    refute user.save

    assert_equal ['User4 name, email must be psense'], user.errors
  end
```

```
# Running:

.F.

Finished in 0.157385s, 19.0615 runs/s, 57.1845 assertions/s.

  1) Failure:
ValidationTest#test_multiple_validation [test/validation_test.rb:44]:
--- expected
+++ actual
@@ -1 +1 @@
-["User4 name must be psense", "User4 email must be presence"]
+["User4 name must be presence"]


3 runs, 9 assertions, 1 failures, 0 errors, 0 skips
```

## Step 8: バリデーションの登録を整理する（GREEN）

```ruby
class ValidationTest < Minitest::Test
  def setup
    User4.db.execute 'DROP TABLE IF EXISTS users'

    User4.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
        name TEXT NOT NULL,
        email TEXT
      )
    SQL
  end

  def test_validation
    user = User4.new(name: nil, email: '')

    refute user.save

    assert_equal ['name must be presence', 'email must be presence'], user.errors
  end

  def test_errors_presence_of
    user = User4.new(name: nil, email: 'user@example.com')

    refute user.save
    refute user.save

    assert_equal ['name must be presence'], user.errors

    user.name = 'Alice'

    assert user.save
    assert_equal [], user.errors
  end

  def test_errors_length
    user = User4.new(name: 'a', email: 'a@example.com')

    refute user.save
    assert_equal ['name must be at least 2 characters long'], user.errors

    user = User4.new(name: 'aaaaaaaaaaa', email: 'a@example.com')

    refute user.save
    assert_equal ['name must be 10 characters or fewer'], user.errors
  end

  # ...
end
```

```ruby
# app/models/base_model.rb

require 'forwardable'
require 'sqlite3'

require_relative '../../presence_validator'
require_relative '../../length_validator'

class BaseModel
  extend Forwardable

  def_delegators 'self.class', :db, :column_names, :quoted_table_name, :quote_column_name, :validators

  class RecordNotFound < StandardError; end

  @column_names = []
  @validators   = []

  class << self
    def inherited(subclass)
      subclass.instance_variable_set :@column_names, @column_names.dup
      subclass.instance_variable_set :@validators, @validators.dup
    end

    # ...

    def validators = @validators

    def validate_presence_of(key)
      validators << PresenceValidator.new(key)
    end

    def validate_length_of(key, minimum: 0, maximum: Float::INFINITY)
      validators << LengthValidator.new(key, minimum:, maximum:)
    end
  end

  # ...

  def save
    quoted_column_names = column_names.map { quote_column_name(it) }.join(', ')

    @errors = []

    validators.each do |validator|
      value = __send__(validator.key)

      @errors.concat validator.validate(value)
    end

    return false unless @errors.empty?

    # ...
  end

  # ...
end

# presence_validator.rb

class PresenceValidator
  def initialize(key)
    @key = key
  end

  attr_reader :key

  def validate(value)
    value.nil? || value.empty? ? ["#{key} must be presence"] : []
  end
end

# length_validator.rb

class LengthValidator
  def initialize(key, minimum: 0, maximum: Float::INFINITY)
    @key     = key
    @minimum = minimum
    @maximum = maximum
  end

  attr_reader :key

  def validate(value)
    return [] unless value

    errors = []

    if value.length < @minimum
      errors << "#{key} must be at least #{@minimum} characters long"
    elsif value.length > @maximum
      errors << "#{key} must be #{@maximum} characters or fewer"
    end

    errors
  end
end

# app/models/5_6_user.rb

require_relative 'base_model'

class User4 < BaseModel
  TABLE_NAME = 'users'

  column :id
  column :name
  column :email

  validate_presence_of :name
  validate_presence_of :email

  validate_length_of :name, minimum: 2, maximum: 10
end
```

```
# Running:

...

Finished in 0.162149s, 18.5015 runs/s, 67.8390 assertions/s.

3 runs, 11 assertions, 0 failures, 0 errors, 0 skips
```

## Step 9: Controllerにバリデーションを書くべきか検討する

オブジェクトを save する前に値の正しさを検証することが目的のため、Controller ではなく Model でチェックするほうが適切

## Step 10: DB制約との違いを考える

NOT NULL制約は NULL の検証しかしないため、空文字は保存できてしまう

アプリケーション側で値が適切かをチェックしたうえでDBに保存したほうが余計なクエリが走らない

## Step 11: saveの流れを整理する（REFACTOR）

- バリデーションで検証して問題がなければINSERT/UPDATEを実行、trueを返す
- 問題があればエラーメッセージをセットしてfalseを返す

上記流れで実装できている

## Step 12: errorsの設計を見直す

バリデーション単位で配列に追加されるため、問題はないと考えている

## Step 13: Modelの責務を言語化する（最重要）

### Modelは何を守るべきか

DBに保存する値が不正ではないか

### Controllerとの違い

Modelはオブジェクトの状態の管理とデータの正しさを担保する
ControllerはModelを通じてデータの取得や作成・更新・削除を行い、リクエストに対して結果を返す

### DBとの違い

ModelはDBのデータとオブジェクトを繋ぐ中間レイヤーであって、DBとは全く違う

## 提出物

### テストコード

```ruby
require_relative 'test_helper'
require_relative '../app/models/5_6_user'

class ValidationTest < Minitest::Test
  def setup
    super

    User4.db.execute 'DROP TABLE IF EXISTS users'

    User4.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
        name TEXT NOT NULL,
        email TEXT
      )
    SQL
  end

  def test_invalid_in_save
    user = User4.new(name: nil, email: 'alice@example.com')

    refute user.save
  end

  def test_validate_presence_of
    user = User4.new(name: nil, email: '')

    refute user.valid?

    assert_equal ['name must be present', 'email must be present'], user.errors

    user.name  = 'Alice'
    user.email = 'alice@example.com'

    assert user.valid?

    assert_equal [], user.errors
  end

  def test_validate_length_of
    user = User4.new(name: 'a', email: 'a@example.com')

    refute user.valid?

    assert_equal ['name must be at least 2 characters long'], user.errors

    user.name = 'aaaaaaaaaaa'

    refute user.valid?

    assert_equal ['name must be 10 characters or fewer'], user.errors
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

require_relative '../../presence_validator'
require_relative '../../length_validator'

class BaseModel
  extend Forwardable

  def_delegators 'self.class', :db, :column_names, :quoted_table_name, :quote_column_name, :validators

  class RecordNotFound < StandardError; end

  @column_names = []
  @validators   = []

  class << self
    attr_reader :column_names, :validators

    def inherited(subclass)
      subclass.instance_variable_set :@column_names, @column_names.dup
      subclass.instance_variable_set :@validators, @validators.dup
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

    def where(conditions)
      placeholders = conditions.keys.map {|k|
        "#{quote_column_name(k)} = ?"
      }.join(' AND ')

      db.execute("SELECT * FROM #{quoted_table_name} WHERE #{placeholders}", conditions.values).map {
        build_from_row(it)
      }
    end

    def quoted_table_name
      quote(self::TABLE_NAME)
    end

    def quote_column_name(column)
      column = column.to_s

      raise ArgumentError unless column_names.include?(column)

      quote(column)
    end

    def validate_presence_of(key)
      validators << PresenceValidator.new(key.to_s)
    end

    def validate_length_of(key, minimum: 0, maximum: Float::INFINITY)
      validators << LengthValidator.new(key.to_s, minimum:, maximum:)
    end

    private

    def quote(name)
      %("#{name.gsub('"', '""')}")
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
    @errors    = []
  end

  attr_reader :errors

  def persisted!
    @persisted = true
  end

  def valid?
    @errors = []

    validators.each do |validator|
      value = @attrs[validator.key]

      @errors.concat validator.validate(value)
    end

    @errors.empty?
  end

  def save
    return false unless valid?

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

  validate_presence_of :name
  validate_presence_of :email

  validate_length_of :name, minimum: 2, maximum: 10
end

# presence_validator.rb

class PresenceValidator
  def initialize(key)
    @key = key
  end

  attr_reader :key

  def validate(value)
    return [] if value && !value.empty?

    ["#{key} must be present"]
  end
end

# length_validator.rb

class LengthValidator
  def initialize(key, minimum: 0, maximum: Float::INFINITY)
    @key     = key
    @minimum = minimum
    @maximum = maximum
  end

  attr_reader :key

  def validate(value)
    return [] unless value

    errors = []

    errors << "#{key} must be at least #{@minimum} characters long" if value.length < @minimum
    errors << "#{key} must be #{@maximum} characters or fewer" if value.length > @maximum

    errors
  end
end
```

### 設計メモ

#### なぜModelにバリデーションを書くのか

Step 9 で回答

#### Controllerとの責務の違い

Step 13 で回答

#### DB制約との違い

Step 9 で回答

#### Modelは何を守るべきか

Step 13 で回答
