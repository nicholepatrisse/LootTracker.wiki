# Database Schema
## `account`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| session_token  | string    | not null, indexed, unique |

has_many characters
has_many games

## `profile`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| name           | string    | not null, indexed, unique |
| account_id     | uuid      | not null,                 |

## `inventory`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| name           | string    | not null, indexed, unique |
| account_id     | uuid      | not null,                 |
| party_loot*    | boolean   | not null, default: false  |
| currency       | integer   |                           |               

Datebase constraint only one for each campaign

## `campaign`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| name           | string    | not null, indexed, unique |
| communal_fund  | boolean   | not null, default: false  |
| sell_ratio     | float     | not null, default: 0.5    |
| currency       | string    | not null,                 |
| gm_id          | uuid      | not null, foreign_key: account_id     |

has_many items
has_many inventories

## `campaign_characters`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| game_id        | string    | not null, indexed, unique |
| character_id   | uuid      | not null,                 |

## `nethys_item`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| nethys_type    | string    | not null, indexed, unique |
| nethys_id      | integer   | not null,                 |
| inventory_id   | string    | not null, indexed, unique |

Note: How much of Nethys' data do we want to save?

## `custom_item`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| name           | string    | not null, indexed, unique |
| level          | integer   | not null,                 |
| value          | integer   | not null,                 |
| desc           | integer   |                           |
| inventory_id   | string    | not null, indexed, unique |

## `wishlist_item`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| item_id        | uuid      | not null,                 |
| character_id   | uuid      | not null,                 |

## `transaction`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| item_id        | uuid      | not null,                 |
| character_id   | uuid      | not null,                 |

