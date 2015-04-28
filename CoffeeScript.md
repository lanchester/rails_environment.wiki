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


# タッチスクリーンのtouchendイベントについて

スマホ等タッチ可能なデバイスでは`click`イベントではなく`touchend`を使った方がレスポンスが良いが、`win8`などタッチ操作とマウス操作両方可能な場合にマウスでの操作ができなくなる。
なのでスマホでは`touchend`を使い、`Windows`では`click`を使う。

```javascript
if('ontouchstart' in window && navigator.platform.indexOf("Win") == -1){
  CLICK_EVENT = 'touchend'
} else {
  CLICK_EVENT = 'click'
}
$(document).on(CLICK_EVENT, function(){
  hoge
});
```
