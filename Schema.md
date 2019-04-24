### `users`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `display name`  | string  | not null, indexed  |
| `profile image url`  | string  |   |
| `email`  | string  | not null, indexed, unique  |
| `password digest`  | string  | not null  |
| `session token`  | string  | not null, indexed, unique  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `direct_messages`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `creator_id`  | integer  | not null, indexed |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `direct_message_participants`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `direct_message_id`  | integer  | not null, indexed |
| `participant_id`  | integer  | not null, indexed |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `channels`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `creator_id`  | integer  | not null, indexed |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `channel_subscribers`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `channel_id`  | integer  | not null, indexed |
| `subscriber_id`  | integer  | not null, indexed |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |
