### `workspaces`
| column_name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `name`  | string  | not null, indexed, unique |
| `creator_email`  | string  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* index on `name, unique: true`

### `users`
| column_name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `workspace_id`  | integer  | not null, foreign key  |
| `display_name`  | string  | not null |
| `email`  | string  | not null, indexed |
| `password_digest`  | string  | not null |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* `workspace_id` references `workspaces`
* index on `[workspace_id, email], unique: true`
* index on `email, unique: true`

### `direct_messages`
| column_name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `creator_id`  | integer  | not null, indexed, foreign key |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* `creator_id` references `users`
* index on `creator_id`

### `direct_message_participants`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `direct_message_id`  | integer  | not null, indexed, foreign key |
| `participant_id`  | integer  | not null, indexed, foreign key |
| `is_muted`  | boolean  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* `participant_id` references `users`
* `direct_message_id` references `direct_messages`
* index on `[participant_id, direct_message_id], unique: true`
* index on `direct_message_id`

### `channels`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `creator_id`  | integer  | not null, indexed, foreign key |
| `name`  | string  | not null |
| `topic`  | string  |  |
| `purpose`  | string  |  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* `creator_id` references `users`
* index on `creator_id`

### `channel_subscribers`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `channel_id`  | integer  | not null, indexed, foreign key |
| `subscriber_id`  | integer  | not null, indexed, foreign key |
| `is_muted`  | boolean  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* `subscriber_id` references `users`
* `channel_id` references `channels`
* index on `[subscriber_id, channel_id], unique: true`
* index on `channel_id`

### `messages`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `sender_id`  | integer  | not null, indexed, foreign key  |
| `parent_type`  | string  | not null |
| `parent_container_id`  | integer  | not null, indexed, foreign key |
| `body`  | text  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
* `sender_id` references `users`
* `parent_container_id` hold polymorphic references to `direct_messages, channels, messages`
* index on `sender_id`
* index on `parent_container_id`
