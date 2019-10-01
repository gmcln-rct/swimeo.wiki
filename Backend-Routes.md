# HTML
* GET / StaticPagesController#root



***


# API Endpoints

## `users`
* GET /api/users/:id - returns the user information of displayed videos and for the User Search feature
* POST /api/users - join (sign up)

## `session`
* POST /api/session - log in
* DELETE /api/session - log out

## `videos`
* GET /api/videos - returns relevant videos 
* GET /api/videos/:id - returns videos
* POST /api/videos - creates a videos
* PATCH /api/videos/:id - edit a videos
* DELETE /api/videos/:id - remove a videos

## `likes`
* POST /api/likes - like a videos
* DELETE /api/videos/:videos_id/likes - unlike a videos

* Likes require login

## `comments`
* POST /api/videos/:videos_id/comments- like a videos
* PATCH /api/videos/:videos_id/comments - edit a comment
* DELETE /api/videos/:videos_id/comments- unlike a videos

* Comments require login
