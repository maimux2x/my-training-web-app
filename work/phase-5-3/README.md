# Consoleモードを実装する — 自作ORMを対話的に検証する

## Step 1: Consoleが必要になる理由を考える

### なぜブラウザを開かずにModelを触りたいのか？

### なぜControllerを通さずに User.all を試したいのか？

### Webリクエストなしで検証できる価値は何か？

3問共通で最小限で確認できるから

## Step 2: 最小のConsole起動スクリプトを作る

```
#!/usr/bin/env ruby

require 'irb'

IRB.start
```

```
$ bin/console   
irb(main):001> 
```

## Step 3: アプリケーションコードを読み込む

```
#!/usr/bin/env ruby

require 'irb'

require_relative '../app/models/user'

IRB.start
```

```
$ bin/console
irb(main):001> User
=> User
```

## Step 4: DB接続を含めて読み込む

```
$ bin/console
irb(main):001> User.all
=> [{"id" => 1, "name" => "Alice", "email" => "alice@example.com"}]
irb(main):002> User.find(1)
=> {"id" => 1, "name" => "Alice", "email" => "alice@example.com"}
```

```ruby
# app/controllers/5_1_users_controller.rb
require_relative 'controller_base'

class Users1Controller < ControllerBase
  $db = SQLite3::Database.new(ENV['db'] || 'db/development.sqlite3').tap { it.results_as_hash = true }

  # ...
end

# app/models/user.rb

require 'sqlite3'

class User
  class RecordNotFound < StandardError; end

  def self.db
    @db ||= SQLite3::Database.new(ENV['db'] || 'db/development.sqlite3').tap { it.results_as_hash = true }
  end

  # ...
end

# test/test_helper.rb

ENV['db'] = 'db/test.sqlite3'
```

## Step 5: Controller経由との違いを観察する

allやfindの実行結果を単体で確認することができる

