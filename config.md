# `application.rb`の設定
`config/application.rb`に設定します。
### 言語
```ruby
# ロケールを日本語に変更
config.i18n.default_locale = :ja
```


### 時間
```ruby
# 表示時のタイムゾーンをJSTに変更
config.time_zone = 'Tokyo'
# DB保存時のタイムゾーンをJSTに変更
config.active_record.default_timezone = :local
```
