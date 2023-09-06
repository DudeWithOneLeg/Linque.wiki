![1kJy42T](https://github.com/DudeWithOneLeg/Linque/assets/121131364/7cbd3e75-e1f1-4a93-8d07-824efcc59f18)

# Backend Routes

### USER POSTS

## GET /posts  // All posts
Authorization
Authentication

## GET /posts/:userId // Users posts
Authorization
Authentication

## POST /posts
Authorization
Authentication

## PUT /posts/:postId
Authorization
Authentication

## DELETE /posts/:postId
Authorization
Authentication

# COMMENTS

## GET /comments/:postId
Authorization
Authentication

## POST/comments/:postId
Authorization
Authentication

## PUT /comments/:postId
Authorization
Authentication

## DELETE /comments/:commentId
Authorization
Authentication

# USER POST IMAGES

## GET /images/:postId 			// Get Post Image(s)
Authorization
Authentication

## GET /images/:userId 			// Get User images
Authorization
Authentication

## POST /images/:postId 		//Create Image for a Post
Authorization
Authentication

## PUT /images/:imageId
Authorization
Authentication

## DELETE /images/:imageId
Authorization
Authentication

# USER EVENTS

## GET /events/:userId			//Get a Users Events
Authorization
Authentication

## POST /events
Authorization
Authentication	
	
## PUT /events/:eventId
Authorization
Authentication

## DELETE /events/:eventId
Authorization
Authentication

# FRIENDS

## GET /friends/:userId
Authorization
Authentication

## POST /friends/:userId
Authorization
Authentication

## PUT /friends/:userId
Authorization
Authentication

## DELETE /friends/:userId
Authorization
Authentication

# CHAT BOT CONVO

## GET /chats/:userId
Authorization
Authentication

## POST /chats/:userId
Authorization
Authentication

## PUT /chats/:chatId
Authorization
Authentication

## DELETE /chats/:chatId
Authorization
Authentication
