# レコードをオブジェクトとして扱う（TDD）

## Step 1: オブジェクトとして扱いたいというテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../app/models/user'

class RecordToObjectTest < Minitest::Test
  def setup
    User.db.execute 'DROP TABLE IF EXISTS users'

    User.db.execute <<~SQL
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

    assert_equal User, User.all.first.class
  end

  private

  def seed_users(users)
    users.each do |user|
      User.db.execute <<~SQL, user.values_at(:id, :name, :email)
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
Expected: User
  Actual: Hash

1 runs, 1 assertions, 1 failures, 0 errors, 0 skips
```
