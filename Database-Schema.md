

## Users
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| username | string | not null |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Indexes**
__Users__ PK Yes, Unique Yes

**Constraints**
__username__ Unique(username)
__email__ Unique(email)

**Sequelize Associations**
hasMany(Products)
hasMany(Reviews)


## Products
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| ownerId | integer | not null FK|
| title | string | not null |
| imageUrl | string | not null |
| description | text | not null |
| purchaseLink | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Constraints**
__purchaseLink__ Unique(purchaseLink) * to not allow duplicate listings 
__description__ VARCHAR(250)
__ownerId__ FK references Users(id)

**Sequelize Associations**
belongsTo(user)

## Reviews
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, PK |
| userId | integer | not null FK|
| productId | integer | not null FK |
| review | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

**Constraints**
__userId__ FK references Users(id)
__productId__ FK references Products(id)

**Sequelize Associations**
belongsTo(user)
belongsTo(product) 