# RailsのviewからCoffeeScriptの関数を呼ぶ
`CoffeeScript`で関数を定義すると`Javascript`へのコンパイル時に`(function(){...}).call(this)`のような即時間数と呼ばれるローカルな関数を定義します。これは名前空間の汚染を防ぐために有効な方法ですが、このままでは`view`から参照することができません。

クラスを作ってなるべく名前空間の汚染を防ぎつつ`view`から参照できるようにします。
```coffeescript
# CoffeeScript
class @Myclass
  myfunc: () ->
    alert "hoge"

@myobj = new Myclass()
```
```ruby
# view
<%= button_tag "go", onclick: "return myobj.myfunc();" %>
```
参考
```coffeescript
class @Myclass
  _hoge = 1  # privateな変数
  _privateFunction = ->  # privateな関数
```