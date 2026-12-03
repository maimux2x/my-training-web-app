# Finder / Query をTDDで共通化する

## Step 1: 同じ処理が他のModelでも必要になるテストを書く（RED）

```ruby
require_relative 'test_helper'
require_relative '../app/models/post'

class FinderQueryTest < Minitest::Test
  def setup
    Post.db.execute 'DROP TABLE IF EXISTS posts'

    Post.db.execute <<~SQL
      CREATE TABLE posts (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT,
        body TEXT
      );
    SQL
  end

  def test_get_all_posts
    seed_posts([
      {id: 1, title: 'Title1', boby: 'Body1'},
      {id: 2, title: 'Title2', body: 'Body1'}
    ])

    assert_equal ['Title1', 'Title2'], Post.all.map(&:title)
  end

  private

  def seed_posts(posts)
    posts.each do |post|
      Post.db.execute <<~SQL, post.values_at(:id, :title, :body)
        INSERT INTO posts (id, title, body)
        VALUES (?, ?, ?)
      SQL
    end
  end
end
```

```
test/finder_query_test.rb:2:in 'Kernel#require_relative': cannot load such file -- /home/maimu/Documents/Source/github.com/speee/training-web-app/work/app/models/post (LoadError)
	from test/finder_query_test.rb:2:in '<main>'
```


