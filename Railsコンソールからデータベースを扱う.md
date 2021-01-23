## 例に使うuserモデルとマイグレーションまで

1. Userテーブルの構造確認

```
id: integer
name: string
email: string
```

2. rails gでuserモデルを作成

`$ rails g model name:string email:string`

3. マイグレーションを実行してテーブルを登録

$ `rails db:migrate`


## モデルの作成と保存

1. userオブジェクトに値を代入

```
> user = User.new(name: "Michael Hartl", email: "michael@example.com")
   (1.4ms)  BEGIN
=> #<User id: nil, name: "Michael Hartl", email: "michael@example.com", created_at: nil, updated_at: nil>
```

2. オブジェクトの有効性を確認

```
> user.valid?
=> true
```

有効なら`true`を返す。

3. データベースにオブジェクトを保存

```
> user.save
   (0.2ms)  SAVEPOINT active_record_1
  User Create (39.9ms)  INSERT INTO "users" ("name", "email", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "id"  [["name", "Michael Hartl"], ["email", "michael@example.com"], ["created_at", "2021-01-23 06:47:15.722426"], ["updated_at", "2021-01-23 06:47:15.722426"]]
   (0.2ms)  RELEASE SAVEPOINT active_record_1
=> true
```

正しく保存できていたら`true`が返ってくる。

## 1メソッドで作成・保存と削除を実行

- 作成・保存

```
> foo = User.create(name: "Foo", email: "foo@bar.com")
   (6.4ms)  SAVEPOINT active_record_1
  User Create (24.1ms)  INSERT INTO "users" ("name", "email", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "id"  [["name", "Foo"], ["email", "foo@bar.com"], ["created_at", "2021-01-23 07:11:16.337295"], ["updated_at", "2021-01-23 07:11:16.337295"]]
   (0.8ms)  RELEASE SAVEPOINT active_record_1
=> #<User id: 2, name: "Foo", email: "foo@bar.com", created_at: "2021-01-23 07:11:16", updated_at: "2021-01-23 07:11:16">
```

ユーザーオブジェクトが返ってくる。

- 削除

```
> foo.destroy
   (0.2ms)  SAVEPOINT active_record_1
  User Destroy (30.8ms)  DELETE FROM "users" WHERE "users"."id" = $1  [["id", 2]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
=> #<User id: 2, name: "Foo", email: "foo@bar.com", created_at: "2021-01-23 07:11:16", updated_at: "2021-01-23 07:11:16">
```

ユーザーオブジェクトが返ってくるが削除されている。

※ 削除されてもメモリ上ではオブジェクトは残っている。

```
> foo
=> #<User id: 2, name: "Foo", email: "foo@bar.com", created_at: "2021-01-23 07:11:16", updated_at: "2021-01-23 07:11:16">
```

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