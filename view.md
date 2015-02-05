#### 日時のフォーマットを変更する
`config/initializers/time_formats.rb`に指定（なければファイルを追加）。
```ruby
Time::DATE_FORMATS[:default] = '%Y/%m/%d %H:%M'
Time::DATE_FORMATS[:datetime] = '%Y/%m/%d %H:%M'
Time::DATE_FORMATS[:date] = '%Y/%m/%d'
Time::DATE_FORMATS[:time] = '%H:%M:%S'
Date::DATE_FORMATS[:default] = '%Y/%m/%d'
```
```ruby
> Time.now.to_s
 => "2014/03/03 15:22" 

> Time.now.to_s(:date)
 => "2014/03/03" 

> Time.now.to_s(:datetime)
 => "2014/03/03 15:23" 

> Time.now.to_s(:time)
 => "15:23:07" 
```

##### railsでの時間の取り扱い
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
