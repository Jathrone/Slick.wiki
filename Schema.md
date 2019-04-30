### `users`
| column_name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `display_name`  | string  | not null, indexed  |
| `email`  | string  | not null, indexed, unique  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

### `direct_messages`
| column_name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `creator_id`  | integer  | not null, indexed |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

### `direct_message_participants`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `direct_message_id`  | integer  | not null, indexed |
| `participant_id`  | integer  | not null, indexed |
| `is_muted`  | boolean  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

### `channels`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `creator_id`  | integer  | not null, indexed |
| `name`  | string  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

### `channel_subscribers`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `channel_id`  | integer  | not null, indexed |
| `subscriber_id`  | integer  | not null, indexed |
| `is_muted`  | boolean  | not null |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |

### `messages`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `sender_id`  | integer  | not null, indexed  |
| `parent_type`  | string  | not null |
| `parent_container_id`  | integer  | not null, indexed |
| `body`  | text  | not null  |
| `created_at`  | datetime  | not null  |
| `updated_at`  | datetime  | not null  |
