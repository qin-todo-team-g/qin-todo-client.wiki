# 環境構築
## インストール

```
$ brew install postgresql
```

## 文字コードを初期化

```
$ initdb /usr/local/var/postgres -E utf8
```

## サーバ起動確認

```
$ postgres -D /usr/local/var/postgres
```

正常に起動されたら`cntrol + c`で停止する

## DBの置き場所設定

```
$ echo 'export PGDATA=/usr/local/var/postgres' >> ~/.bash_profile
```

## バックグラウンド起動

```
$ pg_ctl -l /usr/local/var/postgres/server.log start

```

$ これで起動失敗したら下記で試す

```
$ pg_ctl -D /usr/local/var/postgres -l logfile start
```

server startedとなればOK

## ユーザ作成

```
$ createuser --password qin_todo
→passwordの入力を求められるので`password`と入力してenterキーを押下
```

## ユーザ確認（新たに作成したqin_todoのroleが作成されていること）

```
$ psql -q -c'select * from pg_user' postgres
```

## DB作成

```
$ createdb qin_todo_server_development -O qin_todo
```

## ユーザに権限付与

```
$ psql -q -c'select * from pg_user' postgres
$ psql -d postgres
$ ALTER ROLE qin_todo WITH SUPERUSER CREATEDB;
$ psql -q -c'select * from pg_user' postgres

```

## 開発DBにログイン

```
$ psql -d qin_todo_server_development
```

```
Type "help" for help.

qin_todo_server_development=#
```
と表示されたら`control + d`で抜ける