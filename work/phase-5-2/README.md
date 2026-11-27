# 1テーブル専用ModelをTDDで導入する

## Step 1 ControllerからSQLを消したいというテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../router'
require_relative '../app/controllers/5_2_users_controller'

class ModelTest < Minitest::Test
  def setup
    $db.execute 'DROP TABLE IF EXISTS users'

    $db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      );
    SQL
  end

  def test_get_all_users
    seed_users [
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ]

    assert_equal [
      {'id' => 1, 'name' => 'Alice', 'email' => 'alice@example.com'},
      {'id' => 2, 'name' => 'Bob', 'email' => 'bob@example.com'}
    ], User.all
  end

  private

  def env_for(path, method: 'GET', params: {})
    path, query = path.split('?')

    body = params.map {|k, v|
      "#{CGI.escape(k)}=#{CGI.escape(v)}"
    }.join('&')

    {
      'PATH_INFO'      => path,
      'REQUEST_METHOD' => method,
      'QUERY_STRING'   => query,
      'rack.input'     => StringIO.new(body)
    }
  end

  def write_view(path, html)
    path = File.join('app/views', path)

    FileUtils.mkdir_p File.dirname(path)
    File.write path, html
  end

  def seed_users(users)
    users.each do |user|
      $db.execute <<~SQL, user.values_at(:id, :name, :email)
        INSERT INTO users (id, name, email)
        VALUES (?, ?, ?)
      SQL
    end
  end
end
```

```
# Running:

E

Finished in 0.091626s, 10.9140 runs/s, 0.0000 assertions/s.

  1) Error:
ModelTest#test_get_all_users:
NameError: uninitialized constant ModelTest::User
    test/model_test.rb:28:in 'ModelTest#test_get_all_users'

1 runs, 0 assertions, 0 failures, 1 errors, 0 skips
```

## Step 2: 最小のUserクラスを作る（GREEN）

```ruby
require 'sqlite3'

$db                 = SQLite3::Database.new('db/development.sqlite3')
$db.results_as_hash = true

class User
  def self.all
    $db.execute('SELECT id, name, email FROM users')
  end
end
```

```
# Running:

.

Finished in 0.075360s, 13.2696 runs/s, 13.2696 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```
