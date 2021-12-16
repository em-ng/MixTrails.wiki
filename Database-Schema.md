## `users`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `firstname` | string | not null |
| `lastname` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `parks`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `description` | text | not null |
| `park_type` | string | not null |
| `acreage` | integer | not null |
| `contact` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ index on `name`
+ `has_many trails`

## `trails`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `description` | text | not null |
| `difficulty` | string | not null |
| `length` | float | not null |
| `elevation` | integer | not null |
| `route_type` | string | not null |
| `park_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ `park_id` references `parks`
+ index on `name`
+ `belongs_to park`

## `reviews`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `rating` | integer | not null |
| `activity_date` | date | not null |
| `review_text` | text | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `trail_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ `user_id` references `users`
+ `trail_id` references `trails`

## `photos`
| **column name** | **data type** | **details** |
|---|---|---|
| `id` | integer | not null, primary key |
| `photo_date` | date | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `trail_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ `user_id` references `users`
+ `trail_id` references `trails`

