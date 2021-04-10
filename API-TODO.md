# Documentation from project instructions:
[project.org documentation](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org#objects)

# Author:
POST: update profile

# Followers:
### URL: ://service/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} 
PUT: Add a follower (must be authenticated)

# FriendRequest
??????? model here but dunno if we use

# Post:
### URL: ://service/author/{AUTHOR_ID}/posts/{POST_ID} 
POST update the post (must be authenticated)
DELETE remove the post

### Creation URL ://service/author/{AUTHOR_ID}/posts/ 
GET get recent posts of author (paginated)
POST create a new post but generate a post_id

# Comments:
- paginated


# Likes:
### URL: ://service/author/{author_id}/inbox/
POST: send a like object to {author_id}

### URL: ://service/author/{author_id}/post/{post_id}/likes
GET a list of likes from other authors on author_id’s post post_id

### URL: ://service/author/{author_id}/post/{post_id}/comments/{comment_id}/likes
GET a list of likes from other authors on author_id’s post post_id comment comment_id

# Liked:
### URL: ://service/author/{author_id}/liked
GET list what public things author_id liked.
-    It’s a list of of likes originating from this author

# Inbox:
### URL: ://service/author/{AUTHOR_ID}/inbox
GET: if authenticated get a list of posts sent to {AUTHOR_ID}

POST: send a post to the author

-    if the type is “post” then add that post to the author’s inbox
-    if the type is “follow” then add that follow is added to the author’s inbox to approve later
-    if the type is “like” then add that like to the author’s inbox

DELETE: clear the inbox

- paginated

# Paginated details:
If something is paginated it has query options:

   - page - how many pages of objects have been delivered
   - size - how big is a page
   - Page 4 of objects http://service/posts/{post_id}/comments?page=4
   - Page 4 of objects but 40 per page http://service/posts/{post_id}/comments?page=4&size=40
