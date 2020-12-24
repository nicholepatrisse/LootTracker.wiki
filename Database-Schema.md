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
| campaign_id    | uuid      | not null,                 |
| party_loot*    | boolean   | not null, default: false  |
| currency       | integer   |                           |               
*DB constraint only one for each campaign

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

## `custom_item_transaction`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| name    | string    | not null, indexed, unique |
| notes      | text   | not null,                 |
| currency_credit   | integer    | not null, indexed, unique |
| item_quantity   | integer    | not null, indexed, unique |

## `custom_item_movement`
## `custom_item_transaction`
## `currency_movement`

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

## `transaction`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | uuid      | not null, primary key     |
| item_id        | uuid      | not null,                 |
| character_id   | uuid      | not null,                 |
