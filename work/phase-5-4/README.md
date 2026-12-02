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

## Step 4: find もオブジェクトを返すようにする（RED → GREEN）

```ruby
class RecordToObjectTest < Minitest::Test
  def test_find_returns_user_object
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    assert_equal User2, User2.find(1).class
  end
end
```

```
# Running:

.F

Finished in 0.113434s, 17.6315 runs/s, 26.4472 assertions/s.

  1) Failure:
RecordToObjectTest#test_find_returns_user_object [test/record_to_object_test.rb:33]:
Expected: User2
  Actual: Hash

2 runs, 3 assertions, 1 failures, 0 errors, 0 skips
```

```ruby
class User2
  def self.find(id)
    if user = db.get_first_row('SELECT id, name, email FROM users WHERE id = ?', id)
      User2.new(*user.values)
    else
      raise RecordNotFound
    end
  end
end
```

```
# Running:

..

Finished in 0.128362s, 15.5810 runs/s, 23.3715 assertions/s.

2 runs, 3 assertions, 0 failures, 0 errors, 0 skips
```

## Step 5: 属性アクセスの違和感を解消する（RED）

```ruby
class RecordToObjectTest < Minitest::Test
  def test_user_object_has_attr_accessor
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    user = User2.find(1)

    assert_equal 'Alice', user.name
  end
end
```

```
..E

Finished in 0.181690s, 16.5116 runs/s, 16.5116 assertions/s.

  1) Error:
RecordToObjectTest#test_user_object_has_attr_accessor:
NoMethodError: undefined method 'name' for an instance of User2
    test/record_to_object_test.rb:43:in 'RecordToObjectTest#test_user_object_has_attr_accessor'

3 runs, 3 assertions, 0 failures, 1 errors, 0 skips
```

## Step 6: 属性アクセサを導入する（GREEN）

```ruby
class User2
  # ...

  attr_accessor :id, :name, :email
end
```

```# Running:

...

Finished in 0.162028s, 18.5153 runs/s, 24.6871 assertions/s.

3 runs, 4 assertions, 0 failures, 0 errors, 0 skips
```
