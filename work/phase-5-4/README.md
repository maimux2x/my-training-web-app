# レコードをオブジェクトとして扱う（TDD）

## Step 1: オブジェクトとして扱いたいというテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../app/models/5_4_user'

class RecordToObjectTest < Minitest::Test
  def setup
    User2.db.execute 'DROP TABLE IF EXISTS users'

    User2.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      );
    SQL
  end

  def test_all_returns_array_of_user_object
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    assert_equal User2, User2.all.first.class
  end

  private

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

F

Finished in 0.058805s, 17.0052 runs/s, 17.0052 assertions/s.

  1) Failure:
RecordToObjectTest#test_all_returns_array_of_user_object [test/record_to_object_test.rb:22]:
Expected: User2
  Actual: Hash

1 runs, 1 assertions, 1 failures, 0 errors, 0 skips
```

## Step 2: 最小のオブジェクト変換を実装する（GREEN）

```ruby
class User2
  # ...

  def self.all
    users = db.execute('SELECT id, name, email FROM users')

    users.map {|user|
      User2.new(*user.values)
    }
  end

  # ...

  def initialize(id, name, email)
    @id    = id
    @name  = name
    @email = email
  end
end
```

```
# Running:

.

Finished in 0.058497s, 17.0948 runs/s, 17.0948 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```

## Step 3: all をオブジェクト配列にする（REFACTOR）

```ruby
class RecordToObjectTest < Minitest::Test
  # ...

  def test_all_returns_array_of_user_object
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    users = User2.all

    assert_equal Array, users.class
    assert_equal User2, users.first.class
  end

  # ...
end
```

```
# Running:

.

Finished in 0.080553s, 12.4142 runs/s, 24.8284 assertions/s.

1 runs, 2 assertions, 0 failures, 0 errors, 0 skips
```
