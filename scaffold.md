# scaffold
`scaffold`で作られる`redirect_to @model`は
```ruby
redirect_to model_url(id: @modle.to_param)
# または
redirect_to model_url(id: @model.id)
```
の意味。