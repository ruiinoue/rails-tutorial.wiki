- 例に使うuserモデルとマイグレーションまで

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

