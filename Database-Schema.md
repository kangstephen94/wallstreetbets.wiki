## `User`

| column name  | datatype | detail |
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key  |
| `first_name` | string  | not null  |
| `last_name` | string  | not null  |
| `email` | string  | not null, unique  |
| `buying_power` | integer  | not null  |
| `password_digest` | string  | not null  |
| `session_token` | string  | not null, indexed, unique  |
| `timestamps` | string  |  |

## `Portfolio`

| column name  | datatype | detail |
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key  |
| `user_id` | integer | not null, indexed  |


## `AssetOwnership`

| column name  | datatype | detail |
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key  |
| `asset_id` | integer  | not null, indexed  |
| `portfolio_id` | integer  | not null, indexed  |
| `amount` | integer  |  not null |
| `price_purchased` | integer | not null  |
| `timestamps` | string  |  |

## `Watchlist`

| column name  | datatype | detail |
| ------------- | ------------- | ------------- |
| `id` | integer  | not null, primary key  |
| `user_id` | integer  | not null, indexed  |

## `WatchlistItem`

| column name  | datatype | detail |
| ------------- | ------------- | ------------- |
| `id` | integer  | not null, primary key  |
| `asset_id` | integer  | not null, indexed  |
| `watchlist_id` | integer | not null, indexed  |


## `Asset`

| column name  | datatype | detail |
| ------------- | ------------- | ------------- |
| `id`  | integer  | not null, primary key  |
| `symbol` | string  | not null, unique  |
| `name` | string  | not null, unique  |
| `description` | text  | not null  |
| `ceo` | string  | not null  |
| `num_employees` | integer  | not null  |
| `latest_price` | integer | not null |
| `watchlist_id` | integer | not null, indexed  |