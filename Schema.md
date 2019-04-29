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
| `name`  | string  | not null |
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

### `messages`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `sender_id`  | integer  | not null, indexed  |
| `parent_type`  | string  | not null |
| `parent_container_id`  | integer  | not null, indexed |
| `body`  | text  | not null  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `starred_items`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `starrer_id`  | integer  | not null, indexed  |
| `item_id`  | integer  | not null, indexed |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `react_emojis`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `image_url`  | string  | not null  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `user_reacts`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `reactor_id`  | integer  | not null, indexed  |
| `react_id`  | integer  | not null, indexed  |
| `message_id`  | integer  | not null, indexed  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |

### `notifications`
| column name  | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed  |
| `channel_id`  | integer  | not null, indexed  |
| `is_muted`  | boolean  | not null  |
| `created at`  | datetime  | not null  |
| `updated at`  | datetime  | not null  |