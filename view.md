#### railsでの時間の取り扱い
`rails`では基本的に`DB`に入れるのは全て`UTC`で取り出す時に`JST`で表示します。通常は`rails`が`UTC`で入力してくれるため意識する必要はありません。
```ruby
User.first.created_at.to_s
#=> "2015-02-02 03:37:05 UTC"

User.first.created_at.in_time_zone('Tokyo').to_s
#=> "2015-02-02 12:37:05 +0900"
```
#### 複数行テキストを改行付きで表示
```ruby
simple_format(text)
```
