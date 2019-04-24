### `users`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `username`  | string  | not null, indexed  |
| `email`  | string  | not null, indexed, unique  |
| `password digest`  | string  | not null  |
| `session token`  | string  | not null, indexed, unique  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |