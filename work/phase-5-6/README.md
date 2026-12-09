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
