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

## Step 3: ControllerをModel経由に書き換える（REFACTOR）

```ruby
require_relative 'controller_base'
require_relative '../models/user'

class UsersController < ControllerBase
  def index
    @rows = User.all

    render_view '5_2_users/index'
  end
end
```

```ruby
require_relative 'test_helper'
require_relative '../router'
require_relative '../app/controllers/5_2_users_controller'
require_relative '../app/models/user'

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

    write_view '5_2_users/index.erb', <<~ERB
      <table>
        <thead>
          <tr>
            <th>id</th>
            <th>名前</th>
            <th>メール</th>
          </tr>
        </thead>
        <tbody>
          <% @rows.each do |row| %>
            <tr>
              <td><%= row['id'] %></td>
              <td><%= row['name'] %></td>
              <td><%= row['email'] %></td>
            </tr>
          <% end %>
        </tbody>
      </table>
    ERB

    write_view '5_2_users/show.erb', <<~ERB
      <dl>
        <dt>id</dt>
        <dd><%= @row['id'] %></dd>

        <dt>名前</dt>
        <dd><%= @row['name'] %></dd>

        <dt>メール</dt>
        <dd><%= @row['email'] %></dd>
      </dl>
    ERB
  end

  # ...

  def test_users_index_displays_all_users_via_model
    seed_users([
      { id: 1, name: 'Alice', email: 'alice@example.com' },
      { id: 2, name: 'Bob', email: 'bob@example.com' }
    ])

    router = Router.new
    router.get '/users', to: 'users#index'

    status, _, body = router.call(env_for('/users'))

    assert_equal 200, status
    assert_includes body.join, 'Alice'
    assert_includes body.join, 'Bob'
  end

  private
  # ...
end
```

```
# Running:

..

Finished in 0.148525s, 13.4657 runs/s, 40.3971 assertions/s.

2 runs, 6 assertions, 0 failures, 0 errors, 0 skips
```

## Step 4: find(id) を使いたいというテストを書く（RED）

```ruby
  def test_get_single_user
    seed_users [
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ]

    assert_equal({'id' => 1, 'name' => 'Alice', 'email' => 'alice@example.com'}, User.find(1))
  end
```

```
# Running:

..E

Finished in 0.193306s, 15.5194 runs/s, 31.0388 assertions/s.

  1) Error:
ModelTest#test_get_single_user:
NoMethodError: undefined method 'find' for class User
    test/model_test.rb:86:in 'ModelTest#test_get_single_user'

3 runs, 6 assertions, 0 failures, 1 errors, 0 skips
```

```ruby
  def test_user_not_found
    assert_raises User::RecordNotFound do
      User.find(1)
    end
  end
```

```
# Running:

.F..

Finished in 0.428297s, 9.3393 runs/s, 18.6786 assertions/s.

  1) Failure:
ModelTest#test_user_not_found [test/model_test.rb:90]:
User::RecordNotFound expected but nothing was raised.

4 runs, 8 assertions, 1 failures, 0 errors, 0 skips
```

## Step 5: find を最小実装する（GREEN）

```ruby
class User
  class RecordNotFound < StandardError; end

  # ...

  def self.find(id)
    if user = $db.get_first_row('SELECT id, name, email FROM users WHERE id = ?', id)
      user
    else
      raise RecordNotFound
    end
  end
end

class UsersController < ControllerBase
  # ...

  def show
    begin
      @row = User.find(params['id'])
      render_view '5_2_users/show'
    rescue User::RecordNotFound
      render_text 'NotFound', status: 404
    end
  end
end
```

```
# Running:
....

Finished in 0.424692s, 9.4186 runs/s, 18.8372 assertions/s.

4 runs, 8 assertions, 0 failures, 0 errors, 0 skips
```

## Step 6: all と find の重複に気づく

DBへの接続がグローバル変数になっている

## Step 7: 最小限の共通化を行う（REFACTOR）

```ruby
class User
  # ...

  def self.db
    @db ||= SQLite3::Database.new('db/development.sqlite3').tap { it.results_as_hash = true }
  end

  # ...
end
```

## Step 8: Controllerから見た使いやすさをテストで確認する（RED）

```ruby
## test/model_test.rb

def test_user_search_by_name_via_model
  seed_users([
    { id: 1, name: 'Alice', email: 'alice@example.com' }
  ])

  router = Router.new
  router.get '/users/search', to: 'users#search'

  status, _, body = router.call(env_for('/users/search?name=Alice'))

  assert_equal 200, status
  assert_includes body.join, 'Alice'
end
```

```
# Running:

....F..

Finished in 0.355662s, 19.6816 runs/s, 42.1748 assertions/s.

  1) Failure:
ModelTest#test_user_search_by_name_via_model [test/model_test.rb:131]:
Expected: 200
  Actual: 404

7 runs, 15 assertions, 1 failures, 0 errors, 0 skips
```

## Step 9: 最小修正で通す（GREEN）
```ruby
# app/models/user.rb

class User
  # ...

  def self.search_by_name(name)
    db.execute('SELECT id, name, email FROM users WHERE name = ?', name)
  end
end

# app/controllers/5_2_users_controller.rb

class UsersController < ControllerBase
  # ...

  def search
    @rows = User.search_by_name(params['name'])

    render_view '5_2_users/index'
  end
end
```

```
# Running:

.......

Finished in 0.387121s, 18.0822 runs/s, 43.9139 assertions/s.

7 runs, 17 assertions, 0 failures, 0 errors, 0 skips
```

## Step 10: Modelの責務を言語化する

### Modelは何をするクラスか？

DBからデータを取得して返すクラス

### Controllerと何が違うのか？

DBからデータを取得するためのメソッドを持つこと

### SQLはどこにあるべきか？

ModelBaseのような基底クラス

## 提出物

### テストコード

```ruby
require_relative 'test_helper'
require_relative '../router'
require_relative '../app/controllers/5_2_users_controller'
require_relative '../app/models/user'

class ModelTest < Minitest::Test
  def setup
    User.db.execute 'DROP TABLE IF EXISTS users'

    User.db.execute <<~SQL
      CREATE TABLE users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,
        email TEXT
      );
    SQL

    write_view '5_2_users/index.erb', <<~ERB
      <table>
        <thead>
          <tr>
            <th>id</th>
            <th>名前</th>
            <th>メール</th>
          </tr>
        </thead>
        <tbody>
          <% @rows.each do |row| %>
            <tr>
              <td><%= row['id'] %></td>
              <td><%= row['name'] %></td>
              <td><%= row['email'] %></td>
            </tr>
          <% end %>
        </tbody>
      </table>
    ERB

    write_view '5_2_users/show.erb', <<~ERB
      <dl>
        <dt>id</dt>
        <dd><%= @row['id'] %></dd>

        <dt>名前</dt>
        <dd><%= @row['name'] %></dd>

        <dt>メール</dt>
        <dd><%= @row['email'] %></dd>
      </dl>
    ERB
  end

  def test_get_all_users
    seed_users [
      {id: 1, name: 'Alice', email: 'alice@example.com'},
      {id: 2, name: 'Bob', email: 'bob@example.com'}
    ]

    assert_equal [
      {'id' => 1, 'name' => 'Alice', 'email' => 'alice@example.com'},
      {'id' => 2, 'name' => 'Bob', 'email' => 'bob@example.com'}
    ], User.all.sort_by { it['id'] }
  end

  def test_users_index_displays_all_users_via_model
    seed_users([
      { id: 1, name: 'Alice', email: 'alice@example.com' },
      { id: 2, name: 'Bob', email: 'bob@example.com' }
    ])

    router = Router.new

    router.get '/users', to: 'users2#index'

    status, _, body = router.call(env_for('/users'))

    assert_equal    200,       status
    assert_includes body.join, 'Alice'
    assert_includes body.join, 'Bob'
  end

  def test_get_single_user
    seed_users [
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ]

    assert_equal({'id' => 1, 'name' => 'Alice', 'email' => 'alice@example.com'}, User.find(1))
  end

  def test_user_not_found
    assert_raises User::RecordNotFound do
      User.find(1)
    end
  end

  def test_users_show_displays_single_user_via_model
    seed_users([
      { id: 1, name: 'Alice', email: 'alice@example.com' }
    ])

    router = Router.new

    router.get '/users/:id', to: 'users2#show'

    status, _, body = router.call(env_for('/users/1'))

    assert_equal    200,       status
    assert_includes body.join, 'Alice'
    assert_includes body.join, 'alice@example.com'
  end

  def test_users_show_returns_404_when_user_not_found
    seed_users([])

    router = Router.new

    router.get '/users/:id', to: 'users2#show'

    status, _, _ = router.call(env_for('/users/999'))

    assert_equal 404, status
  end

  def test_user_search_by_name_via_model
    seed_users([
      { id: 1, name: 'Alice', email: 'alice@example.com' }
    ])

    controller      = Users2Controller.new(MyRequest.new(env_for('/users/search?name=Alice')))
    status, _, body = controller.dispatch(:search)

    assert_equal    200,       status
    assert_includes body.join, 'Alice'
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
      User.db.execute <<~SQL, user.values_at(:id, :name, :email)
        INSERT INTO users (id, name, email)
        VALUES (?, ?, ?)
      SQL
    end
  end
end
```

### 実装コード

```ruby
# app/models/user.rb

require 'sqlite3'

class User
  class RecordNotFound < StandardError; end

  def self.db
    @db ||= SQLite3::Database.new('db/development.sqlite3').tap { it.results_as_hash = true }
  end

  def self.all
<<<<<<< HEAD
    db.execute('SELECT id, name, email FROM users').sort_by { it['id'] }
=======
    db.execute('SELECT id, name, email FROM users')
>>>>>>> 8493534 (まとめ)
  end

  def self.find(id)
    if user = db.get_first_row('SELECT id, name, email FROM users WHERE id = ?', id)
      user
    else
      raise RecordNotFound
    end
  end

  def self.search_by_name(name)
    db.execute('SELECT id, name, email FROM users WHERE name = ?', name)
  end
end

# app/controllers/5_2_users_controller.rb

require_relative 'controller_base'
require_relative '../models/user'

<<<<<<< HEAD
require_relative 'controller_base'
require_relative '../models/user'

=======
>>>>>>> 8493534 (まとめ)
class Users2Controller < ControllerBase
  def index
    @rows = User.all

    render_view '5_2_users/index'
  end

  def show
<<<<<<< HEAD
    @row = User.find(params['id'])

    render_view '5_2_users/show'
  rescue User::RecordNotFound
    render_text 'NotFound', status: 404
=======
    begin
      @row = User.find(params['id'])
      render_view '5_2_users/show'
    rescue User::RecordNotFound
      render_text 'NotFound', status: 404
    end
>>>>>>> 8493534 (まとめ)
  end

  def search
    @rows = User.search_by_name(params['name'])

    render_view '5_2_users/index'
  end
end
```

## 設計メモ

### なぜModelが必要になったか

<<<<<<< HEAD
分かりません

### Controllerから何が消えたか

SQL

### Modelに何が集まったか

DBへの接続とSQL

### 今のModelの限界は何か

DBを扱うための処理の汎用化がされていない
=======
Controller でデータの取得や扱いやすい形への成形をしていたため

### Controllerから何が消えたか

DBへの接続と問い合わせ

### Modelに何が集まったか

Controllerから消えたDBへの接続と問い合わせ

### 今のModelの限界は何か

DBを扱うための処理の共通化がされていない
>>>>>>> 8493534 (まとめ)
