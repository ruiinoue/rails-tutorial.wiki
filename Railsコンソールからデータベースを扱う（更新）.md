- userオブジェクトに値を代入して更新する

```
> user    
=> #<User id: 1, name: "Michael Hartl", email: "michael@example.com", created_at: "2021-01-23 06:47:15", updated_at: "2021-01-23 06:47:15">
> user.email = "mhartl@example.net"
=> "mhartl@example.net"
> user.save
   (9.3ms)  SAVEPOINT active_record_1
  User Update (37.5ms)  UPDATE "users" SET "email" = $1, "updated_at" = $2 WHERE "users"."id" = $3  [["email", "mhartl@example.net"], ["updated_at", "2021-01-23 07:58:21.523020"], ["id", 1]]
   (0.2ms)  RELEASE SAVEPOINT active_record_1
=> true
```

属性に値を代入して保存する（save）。

```
>  user.created_at
=> Sat, 23 Jan 2021 06:47:15 UTC +00:00
> user.updated_at
=> Sat, 23 Jan 2021 07:58:21 UTC +00:00
```

タイムスタンプが更新されていることがわかる。

```
> user.email = "foo@bar.com"
=> "foo@bar.com"
> user.reload.email
  User Load (9.8ms)  SELECT "users".* FROM "users" WHERE "users"."id" = $1 LIMIT $2  [["id", 1], ["LIMIT", 1]]
=> "mhartl@example.net"
```

変更せずに再読み込みをする（reload）と元の値に戻る。

- updateメソッド

```
> user.update(name: "The Dude", email: "dude@abides.org")
   (0.8ms)  SAVEPOINT active_record_1
  User Update (16.8ms)  UPDATE "users" SET "email" = $1, "name" = $2, "updated_at" = $3 WHERE "users"."id" = $4  [["email", "dude@abides.org"], ["name", "The Dude"], ["updated_at", "2021-01-23 08:03:58.673225"], ["id", 1]]
   (2.1ms)  RELEASE SAVEPOINT active_record_1
=> true
```

変更と保存を同時に行う。

- update_attributeメソッド

```
> user.update_attribute(:name, "El Duderino")
   (0.2ms)  SAVEPOINT active_record_1
  User Update (10.2ms)  UPDATE "users" SET "name" = $1, "updated_at" = $2 WHERE "users"."id" = $3  [["name", "El Duderino"], ["updated_at", "2021-01-23 08:04:42.336562"], ["id", 1]]
   (0.2ms)  RELEASE SAVEPOINT active_record_1
=> true
```

特定の属性のみ変更できる（今回は`:name`）。