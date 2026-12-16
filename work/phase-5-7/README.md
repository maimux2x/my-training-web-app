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
