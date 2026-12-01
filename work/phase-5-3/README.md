# Consoleモードを実装する — 自作ORMを対話的に検証する

## Step 1: Consoleが必要になる理由を考える

### なぜブラウザを開かずにModelを触りたいのか？

確認したいコードをその場で入力して結果を得ることができるから

### なぜControllerを通さずに User.all を試したいのか？

同上

### Webリクエストなしで検証できる価値は何か？

開発が進めやすい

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

$db = SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }

class Users1Controller < ControllerBase
  # ...
end

# app/models/user.rb

require 'sqlite3'

class User
  class RecordNotFound < StandardError; end

  def self.db
    @db ||= SQLite3::Database.new("db/#{ENV.fetch('APP_ENV', 'development')}.sqlite3").tap { it.results_as_hash = true }
  end

  # ...
end

# test/test_helper.rb

ENV['APP_ENV'] = 'test'
```

## Step 5: Controller経由との違いを観察する

allやfindの実行結果を単体で確認することができる

## Step 6: ORMの違和感をConsoleで発見する

User.allやUser.find(1)の実行結果のクラスがArrayやHashになっていることに違和感を感じる

```
$ bin/console                   
irb(main):001> users = User.all
=> [{"id" => 1, "name" => "Lisa", "email" => "lisa@example.com"}, {"id" => 2, "name" => "Alice", "email" => "alice@example.com"}]
irb(main):002> users.class
=> Array

user = User.find(1)
=> {"id" => 1, "name" => "Lisa", "email" => "lisa@example.com"}
irb(main):004> user.class
=> Hash

user['name']
=> "Lisa"
```

## Step 7: Consoleを今後の検証手順に組み込む

ガイダンスのみ

## Step 8: Rails console と比較する

Rails consoleはRails環境全体を読み込んで使用できる。
サンドボックスモードやapp/helperインスタンスにもアクセスできる。

## Step 9:「対話的に触れる価値」を言語化する（最重要）

### Consoleは何のためにあるのか

ブラウザやテストを介さずに実装内容を確かめるため

### なぜORMと相性が良いのか

分かりません。

### なぜConsoleはテストの代替ではないのか

テストは事前に用意したものを繰り返し実行できる
Consoleは確認したいコードをその場で入力して結果を得ることができる

目的が違う

### なぜ今後のORM開発でConsoleを使い続けるのか

テストと組み合わせて使うことで開発が進めやすくなるため
