## Frontend:
* `/login` (although I'm thinking about making this just a modal)
* `/signup` 
* `/` - homepage, personalized based on current_user
* `/users/:userId` - profile page, defaults to latest
    * `/users/:userId/claps` - articles user has recommended
    * `/users/:userId/latest` - latest articles by user
    * `/users/:userId/responses` - comments by user
    * `/users/:userId/bookmarks` - bookmarks by user
* `/articles/:articleId` - article show
* `/articles/new` - write new article
* `/articles/:articleId/edit` - edit article
* `/responses/:responseId` - individual response show
* `/responses/:responseId/edit` - individual response edit
* `/topics/:topic` (will just use topic title to route instead of id since that looks better, restricted to 20 characters to avoid unwieldy urls)

## API endpoints
### `users`
* `GET /api/users/` - get users for user search
* `GET /api/users/:userId` - get full user information for user profile show, including article/response ids
* `POST /api/users` - sign up
* `PATCH /api/users/:userId` - edit information
* `DELETE /api/users/:userId` - delete account
### `articles`
* `GET /api/articles/` - get articles for article search
* `GET /api/articles/:articleId` - get article
* `POST /api/articles/` - new article
* `PATCH /api/articles/:articleId` - edit article
* `DELETE /api/articles/:articleId` - delete article
 ###
### `follows`
* `POST /api/follows` - follow a user (current user id and followed user id sent in params)
* `DELETE /api/follows/:followId` - unfollow
### `claps`
* `POST /api/articles/:articleId/clap` - recommend an article
* `DELETE /api/claps/:clapId` - unrecommend
### `topics`
* `GET /api/topics/:topicId - get ids for all articles for a topic
* `GET /api/topics` - get all topics for suggesting tags on new article
* `POST /api/topics` - new topic
* `POST /api/topicTags` - new topic tag on article
### `bookmarks`
* `POST /api/bookmarks` - bookmark an article
* `DELETE /api/bookmarks/:bookmarkId` - unbookmark 