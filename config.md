### 言語
```ruby
# ロケールを日本語に変更
config.i18n.default_locale = :ja
```


### 時間
`config/application.rb`にタイムゾーン設定を追加
```ruby
# 表示時のタイムゾーンをJSTに変更
config.time_zone = 'Tokyo'
# DB保存時のタイムゾーンをJSTに変更
config.active_record.default_timezone = :local
```

#### タイムゾーン設定をしない場合、違うタイムゾーンの日時を取り出す場合
```ruby
User.first.created_at.to_s
#=> "2015-02-02 03:37:05 UTC"

User.first.created_at.in_time_zone('Tokyo').to_s
#=> "2015-02-02 12:37:05 +0900"
```