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

Datebase constraint only one for each campaign

## `campaign`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| name           | string    | not null, indexed, unique |
| communal_fund  | boolean   | not null, default: false  |
| sell_ratio     | float     | not null, default: 0.5    |
| gm_id          | uuid      | not null, foreign_key: account_id     |

has_many items
has_many inventories

## `campaign_characters`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| game_id        | string    | not null, indexed, unique |
| character_id   | uuid      | not null,                 |

## `item`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| nethys_type    | string    | not null, indexed, unique |
| nethys_id      | integer   | not null,                 |

Note: How much of Nethys' data do we want to save?

## `inventory_item`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| inventory_id   | string    | not null, indexed, unique |
| item_id        | uuid      | not null, indexed, unique |

## `wishlist_item`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| item_id        | uuid      | not null,                 |
| character_id   | uuid      | not null,                 |

