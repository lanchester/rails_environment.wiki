Railsで関連レコード数を集計するには以下の２つの方法があります

- counter_cache
- counter_culture

counter_cacheはRails3からの機能で、関連するテーブルのレコード数をカウントします
counter_cultureはgemで、counter_cacheよりも高機能です

これらには以下の特徴があります

## counter_cache
- テーブルのカウントが同一トランザクション内で行われるため、デッドロックが発生する可能性がある（結構頻発するという話も）
- カウント対象テーブルが深い階層だと対応できない（1階層のみ対応可）

## counter_culture
- テーブルのカウントが対象テーブルの更新と別トランザクションで行われるため、デッドロックは発生しない
- テーブルのカウントが対象テーブルの更新と別トランザクションで行われるため、値の不整合が生じる場合がある
- カウント対象テーブルとカウントを書き込むテーブルのリレーション解消が深い場合でも、モデルのアソシエーションで辿ることができれば対応できる
- カウント数を書き込むカラム名を動的に変更可能
- カウント数を書き込むカラム名の指定にブロックを渡せるため、条件によってカウントさせることができる

カウント方式はいずれも現在の数に＋１する以下の様なSQLが実行されます

```
UPDATE `action_summaries` SET `main_action_count` = COALESCE(`main_action_count`, 0) + 1 WHERE `action_summaries`.`id` = 1
```

### counter_cultureを使うときの注意点
counter_cultureは対象データ更新のトランザクションの外でカウント処理を行うため、テストを書く際に工夫が必要となる
例えばRSpecでDatabaseCleanerを使っている場合には`DatabaseCleaner.strategy = :trunsaction`の設定だとテストが通らない
この場合には、`DatabaseCleaner.strategy = :truncation`で動かす必要があるため以下のように対応した

まず、spec_helperで`truncation: true`のメタデータを受け取った場合にはtruncationモードで動くように追記して

```spec_helper.rb
config.before(:each) do
  DatabaseCleaner.strategy = example.metadata[:truncation] ? :truncation : :transaction
  DatabaseCleaner.start
end
```

テスト時には対象のテストで`truncation: true`を渡して対応

```
describe ActionSummary, truncation: true do

end
```