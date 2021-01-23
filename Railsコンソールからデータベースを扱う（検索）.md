## オブジェクトの検索

- findメソッド

```
> User.find(1)
  User Load (8.6ms)  SELECT "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", 1], ["LIMIT", 1]]
=> #<User id: 1, name: "Michael Hartl", email: "michael@example.com", created_at: "2021-01-23 06:47:15", updated_at: "2021-01-23 06:47:15">
```

`User.find(n)`でn番目（id = n）のオブジェクトが検索できる。

```
> User.find(2)
  User Load (10.1ms)  SELECT "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", 2], ["LIMIT", 1]]
Traceback (most recent call last):
        1: from (irb):17
ActiveRecord::RecordNotFound (Couldn't find User with 'id'=2)
```

`User.destroy`で`foo`が削除されたことも確認できる。

- find_byメソッド

```
User.find_by(email: "michael@example.com")
  User Load (6.2ms)  SELECT "users".* FROM "users" WHERE "users"."email" = $1 LIMIT $2  [["email", "michael@example.com"], ["LIMIT", 1]]
=> #<User id: 1, name: "Michael Hartl", email: "michael@example.com", created_at: "2021-01-23 06:47:15", updated_at: "2021-01-23 06:47:15">
```

特定の属性（今回は`:email`）で検索をかけることもできる。

- firstメソッド

```
> User.first
  User Load (6.6ms)  SELECT "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT $1  [["LIMIT", 1]]
=> #<User id: 1, name: "Michael Hartl", email: "michael@example.com", created_at: "2021-01-23 06:47:15", updated_at: "2021-01-23 06:47:15">
```

データベースの最初のユーザーを返す。

- allメソッド

```
> User.all
  User Load (3.0ms)  SELECT "users".* FROM "users" LIMIT $1  [["LIMIT", 11]]
=> #<ActiveRecord::Relation [#<User id: 1, name: "Michael Hartl", email: "michael@example.com", created_at: "2021-01-23 06:47:15", updated_at: "2021-01-23 06:47:15">, #<User id: 3, name: "Michael Hartl2", email: "michael2@example.com", created_at: "2021-01-23 07:24:03", updated_at: "2021-01-23 07:24:03">, #<User id: 4, name: "Michael Hartl3", email: "michael3@example.com", created_at: "2021-01-23 07:24:19", updated_at: "2021-01-23 07:24:19">]>
```

データベースのすべてのデータを返す。