# users

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null         |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| location        | string    | not null         |
| user_photo_id   | bigint    | foreign key      |

# groups
| Column Name    | Data Type | Details          |
|----------------|-----------|------------------|
| id             | bigint    | primary key      |
| name           | string    | not null, unique |
| description    | text      | not null         |
| member_label   | string    |                  |
| cover_photo_id | bigint    | foreign key      |
| zipcode        | integer   | index            |
| url            | string    |                  |
| owner_id       | bigint    | foreign key      |
| visibility     | boolean   | not null         |

# events
| Column Name    | Data Type | Details         |
|----------------|-----------|-----------------|
| id             | bigint    | primary key     |
| title          | string    | not null, index |
| date_time      | date      | not null, index |
| duration       | float     | not null        |
| event_photo_id | integer   |                 |
| description    | text      | not null        |
| online         | boolean   | not null        |
| venue          | string    |                 |
| group_id       | bigint    | foreign key     |

# keywords
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword     | string    | not null        |

# group_keywords
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword_id  | string    | foreign key     |
| group_id    | bigint    | foreign key     |

# interests
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword_id  | bigint    | foreign key     |
| user_id     | bigint    | foreign key     |

# members
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | bigint    | primary key |
| member_id   | bigint    | foreign key |
| title       | string    |             |
| group_id    | bigint    | foreign key |

# attendees
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | bigint    | primary key |
| attendee_id | bigint    | foreign key |
| rsvp_status | string    | not null    |
| event_id    | bigint    | foreign key |
| guest_count | integer   | not null    |

RSVP can be either Going, Not Going, or Waitlisted

# saved_events
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | bigint    | primary key |
| event_id    | bigint    | foreign key |
| user_id     | bigint    | foreign key |

# event_topics
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword_id  | string    | foreign key     |
| event_id    | bigint    | foreign key     |