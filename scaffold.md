# scaffold
`scaffold`で作られる`redirect_to @model`は
```ruby
redirect_to model_url(id: @modle.to_param)
# または
redirect_to model_url(id: @model.id)
```
の意味。

### redirectとrenderの違い
#### redirect_to
* 指定した`controller`、`action`に再度リクエストを送信
* `controller`のインスタンス変数は、リダイレクト先で新たに生成
* `create`等の処理成功時に指定

#### render
* `controller`で処理した結果の出力先`View`を指定する
* `controller`のインスタンス変数は、そのままViewに渡される
* `create`等の処理失敗時に指定