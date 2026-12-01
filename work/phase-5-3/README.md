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
