![DBSchema](https://user-images.githubusercontent.com/86331220/153957374-5a7554d9-0ebd-4e14-91d3-cfa8966fc232.png)


## Users

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| username    | varchar(50) | not null, unique      |
| email       | varchar(256) | not null, unique      |           
| hashed_password   | varchar(60)      | not null |
| created_at  | timestamp      | not null |
| updated_at  | timestamp      | not null |

- Many:
    - The user has many phrases.
    - The user has many comments

## Phrases
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| user_id    | integer   | not null, foreign key { references: user }   |
| title    | varchar(100) | not null  |           
| description   | varchar(256)      | not null |
| media_url   | varchar(256)      |  |
| category_id    | integer   | not null, foreign key { references: category }   |
| created_at  | timestamp      | not null |
| updated_at  | timestamp      | not null |

- One:
    - The phrase belongs to the user.
    - The phrase belongs to a category.

- Many:
    - The phrase has many comments.


## Comments
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| user_id    | integer | not null, foreign key { references: user }  |
| content  | varchar(256) | not null  |    
| phrase_id | integer | not null, foreign key { references: phrase } |       
| created_at  | timestamp      | not null |
| updated_at  | timestamp      | not null |

- One:
    - The comment belongs to the user
    - The comment belongs to the phrase



## Categories
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| title  | varchar(100) | not null  |    
| created_at  | timestamp      | not null |
| updated_at  | timestamp      | not null |

- Many:
    - The category can have many phrases
