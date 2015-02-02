# RailsのviewからCoffeeScriptの関数を呼ぶ
`CoffeeScript`で関数を定義すると`Javascript`へのコンパイル時に`(function(){...}).call(this)`のような即時間数と呼ばれるローカルな関数を定義します。これは名前空間の汚染を防ぐために有効な方法ですが、このままでは`view`から参照することができません。

クラスを作ってなるべく名前空間の汚染を防ぎつつ`view`から参照できるようにします。
```ruby
# CoffeeScript
class @Myclass
  myfunc: () ->

@myobj = new Myclass()

# view
<%= button_tag "go", onclick: "return myobj.myfunc();" %>
```