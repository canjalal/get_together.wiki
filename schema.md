# users

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, index  |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| session_token   | string    | not null, unique |
| location        | string    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

## indexes
* index on __name__
* index on __email, unique: true__
* index on __session_token, unique: true__

## has many:
* interests
* owned_groups (__groups__)
* memberships
* signups
* saved_events
## has many through:
* suggested_groups (__groups__) through interests (__keywords__)
* suggested_events (__events__) through event_topics through interests
* joined_groups (__groups__) through memberships
* events_attending (__events__) through signups through memberships
* keywords through interests

# groups
| Column Name    | Data Type | Details          |
|----------------|-----------|------------------|
| id             | bigint    | primary key      |
| name           | string    | not null, unique |
| description    | text      | not null         |
| member_label   | string    |                  |
| zipcode        | integer   | index            |
| url            | string    |                  |
| owner_id       | bigint    | foreign key      |
| visibility     | boolean   | not null         |
| created_at     | datetime  | not null         |
| updated_at     | datetime  | not null         |

## indexes
* index on __name, unique: true__
* index on __zipcode__
* __owner_id__ references __users__

## belongs to:
* owner (__user__)

## has many:
* events
* memberships
* group_keywords (__keywords__)

## has many through:
* related groups (__groups__) through group_keywords (__keywords__)
* members (__users__) through memberships

# events
| Column Name    | Data Type | Details         |
|----------------|-----------|-----------------|
| id             | bigint    | primary key     |
| title          | string    | not null, index |
| date_time      | datetime  | not null, index |
| duration       | float     | not null        |
| description    | text      | not null        |
| online         | boolean   | not null        |
| venue          | string    |                 |
| group_id       | bigint    | foreign key     |
| created_at     | datetime  | not null        |
| updated_at     | datetime  | not null        |

## indexes
* index on __title__
* index on __date_time__
* __group_id__ references __groups__

## belongs to:
* group

## has many:
* event_topics (__keywords__)

## has many through:
* attendees (__users__) through signups

# keywords
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | bigint    | primary key      |
| keyword     | string    | not null, unique |
| created_at  | datetime  | not null         |
| updated_at  | datetime  | not null         |

## indexes
* index on __keyword, unique: true__

## has many:
* group_keywords
* event_topics
* interests

## has many through:
* events through event_topics
* groups through group_keywords
* users through interests

# group_keywords
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword_id  | string    | foreign key     |
| group_id    | bigint    | foreign key     |
| created_at  | datetime  | not null        |
| updated_at  | datetime  | not null        |

## indexes
* __keyword_id__ references __keywords__
* __group_id__ references __groups__

## belongs to:
* keyword
* group

# interests
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword_id  | bigint    | foreign key     |
| user_id     | bigint    | foreign key     |
| created_at  | datetime  | not null        |
| updated_at  | datetime  | not null        |

## indexes
* __keyword_id__ references __keywords__
* __user_id__ references __users__

## belongs to:
* keyword
* user

# memberships
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | bigint    | primary key |
| member_id   | bigint    | foreign key |
| title       | string    |             |
| join_date   | date      |             |
| last_visit  | date      | not null    |
| group_id    | bigint    | foreign key |
| created_at  | datetime  | not null    |
| updated_at  | datetime  | not null    |

## indexes
* __member_id__ references __users__
* __group_id__ references __groups__

## belongs to:
* member (__user__)
* group

## has many:
* events_attending (__events)

# signups
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | bigint    | primary key |
| attendee_id | bigint    | foreign key |
| rsvp_status | string    | not null    |
| event_id    | bigint    | foreign key |
| guest_count | integer   | not null    |
| created_at  | datetime  | not null    |
| updated_at  | datetime  | not null    |

## indexes
* __attendee_id__ references __users__ (this may be changed to reference memberships instead)
* __event_id__ references __events__

## belongs to:
* attendee (__user__)
* event

RSVP can be either Going, Not Going, or Waitlisted

# saved_events
| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | bigint    | primary key |
| event_id    | bigint    | foreign key |
| user_id     | bigint    | foreign key |
| created_at  | datetime  | not null    |
| updated_at  | datetime  | not null    |

## indexes
* __event_id__ references __events__
* __user_id__ references __users__

## belongs to:
* event
* user

# event_topics
| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| id          | bigint    | primary key     |
| keyword_id  | string    | foreign key     |
| event_id    | bigint    | foreign key     |
| created_at  | datetime  | not null        |
| updated_at  | datetime  | not null        |

# indexes
* __keyword_id__ references __keywords__
* __event_id__ references __events__

## belongs to:
* keyword
* event