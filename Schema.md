# DATABASE SCHEMA

## Users

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| first_last_name        	| string    	| not null, indexed, unique 	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

* index on first_last_name, unique: true
* index on email, unique: true
* index on session_token, unique: true

***


## Videos

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key, unique  	|
| title         	| string    	| not null, indexed, unique 	|
| description          	| string    	| not null, indexed, unique 	|
| video_url          	| string    	| not null, indexed, unique 	|
| creator_id          	| integer    	| not null, indexed, foreign key	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

* index on creator_id 
* creator_id  references users


***


## Likes

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| user_id     	| integer   	| not null, indexed, foreign key 	|
| video_id    	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* user_id references users
* video_id references video
* index on [:video_id, :user_id], unique: true

Polymorhpic association?


***

## Comments

| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| body        	| text      	| not null                       	|
| user_id     	| integer   	| not null, indexed, foreign key 	|
| video_id    	| integer   	| not null, indexed, foreign key 	|
| created_at  	| datetime  	| not null                       	|
| updated_at  	| datetime  	| not null                       	|

* user_id references users
* video_id references video
* index on [:video_id, :user_id], unique: true