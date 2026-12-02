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

## Viewからの扱いやすさを確認する（RED）

```ruby
# app/controllers/5_4_users_controller.rb

require_relative 'controller_base'
require_relative '../models/5_4_user'

class Users4Controller < ControllerBase
  def index
    @rows = User2.all

    render_view '5_4_users/index'
  end

  def show
    @row = User2.find(params['id'])

    render_view '5_4_users/show'
  rescue User2::RecordNotFound
    render_text 'NotFound', status: 404
  end

  def search
    @rows = User2.search_by_name(params['name'])

    render_view '5_4_users/index'
  end
end

# test/record_to_object_test.rb

require_relative 'test_helper'
require_relative '../router'
require_relative '../app/controllers/5_4_users_controller'
require_relative '../app/models/5_4_user'

class RecordToObjectTest < Minitest::Test
  def setup
    # ...

    write_view '5_4_users/index.erb', <<~ERB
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
            <td><%= row.id %></td>
            <td><%= row.name %></td>
            <td><%= row.email %></td>
            </tr>
          <% end %>
        </tbody>
      </table>
    ERB

    write_view '5_4_users/show.erb', <<~ERB
      <dl>
        <dt>id</dt>
        <dd><%= @row.id %></dd>

        <dt>名前</dt>
        <dd><%= @row.name %></dd>

        <dt>メール</dt>
        <dd><%= @row.email %></dd>
      </dl>
    ERB
  end

  # ...

  def test_user_object_has_attr_accessor_in_view
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    router = Router.new

    router.get '/users', to: 'users4#index'

    status, _, body = router.call(env_for('/users'))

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

  # ...
end
```

```
# Running:
....

Finished in 0.221060s, 18.0946 runs/s, 31.6656 assertions/s.

4 runs, 7 assertions, 0 failures, 0 errors, 0 skips
```

## Step 8: 最小修正で通す（GREEN）

できていた

## Step 9: DBの構造が漏れていないか確認する

残っていない

## Step 10: 重複に気づく

カラム名と属性の対応は手書きしている

## Step 11: 最小限の整理を行う（REFACTOR）

分かりません。

## Step 12: 「なぜオブジェクトにしたのか」を言語化する

### なぜ配列やハッシュではダメだったのか

DBから取得したデータをオブジェクトとして扱えていなかったから。

### オブジェクトにすることで何が良くなったか

オブジェクトの属性へのアクセスがやりやすくなった

### ORMの本質は何か

DBから取得したデータをオブジェクトへ変換すること

## 提出物

### テストコード

```ruby
require_relative 'test_helper'
require_relative '../router'
require_relative '../app/controllers/5_4_users_controller'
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

    write_view '5_4_users/index.erb', <<~ERB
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
            <td><%= row.id %></td>
            <td><%= row.name %></td>
            <td><%= row.email %></td>
            </tr>
          <% end %>
        </tbody>
      </table>
    ERB

    write_view '5_4_users/show.erb', <<~ERB
      <dl>
        <dt>id</dt>
        <dd><%= @row.id %></dd>

        <dt>名前</dt>
        <dd><%= @row.name %></dd>

        <dt>メール</dt>
        <dd><%= @row.email %></dd>
      </dl>
    ERB
  end

  def test_all_returns_array_of_user_object
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    users = User2.all

    assert_equal Array, users.class
    assert_equal User2, users.first.class
  end

  def test_find_returns_user_object
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    assert_equal User2, User2.find(1).class
  end

  def test_user_object_has_attr_accessor
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    user = User2.find(1)

    assert_equal 'Alice', user.name
  end

  def test_user_object_has_attr_accessor_in_view
    seed_users([
      {id: 1, name: 'Alice', email: 'alice@example.com'}
    ])

    router = Router.new

    router.get '/users', to: 'users4#index'

    status, _, body = router.call(env_for('/users'))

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
# app/models/5_4_user.rb

require 'sqlite3'

class User2
  class RecordNotFound < StandardError; end

  def self.db
    @db ||= SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }
  end

  def self.all
    users = db.execute('SELECT id, name, email FROM users')

    users.map {|user|
      User2.new(*user.values)
    }
  end

  def self.find(id)
    if user = db.get_first_row('SELECT id, name, email FROM users WHERE id = ?', id)
      User2.new(*user.values)
    else
      raise RecordNotFound
    end
  end

  def self.search_by_name(name)
    db.execute('SELECT id, name, email FROM users WHERE name = ?', name)
  end

  def initialize(id, name, email)
    @id    = id
    @name  = name
    @email = email
  end

  attr_accessor :id, :name, :email
end

# app/controllers/5_4_users_controller.rb

require_relative 'controller_base'
require_relative '../models/5_4_user'

class Users4Controller < ControllerBase
  def index
    @rows = User2.all

    render_view '5_4_users/index'
  end

  def show
    @row = User2.find(params['id'])

    render_view '5_4_users/show'
  rescue User2::RecordNotFound
    render_text 'NotFound', status: 404
  end

  def search
    @rows = User2.search_by_name(params['name'])

    render_view '5_4_users/index'
  end
end
```

### 設計メモ

#### なぜレコードをオブジェクトにしたのか

Userクラスのレコードを取得したのにそのクラスがArrayやHashであることに違和感があるから。

#### 配列 / ハッシュとの違い

モデルのクラスのインスタンスになっている。

#### Modelの責務はどう変わったか

レコードをオブジェクトに変換する責務に変わった。

#### 次にどんな抽象化が欲しくなるか

オブジェクトの初期化処理をモデルごとではなく汎用的にしたい。
