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
    user = User4.new(name: '', email: '')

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
