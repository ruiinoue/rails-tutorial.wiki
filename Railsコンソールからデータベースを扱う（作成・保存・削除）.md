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