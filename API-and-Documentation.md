# Hermes Api Documentation

live version: [https://hermes-cmput404.herokuapp.com/](https://hermes-cmput404.herokuapp.com/)


### Request Headers
    - Local Request: {
        Authorization: CSRF Token,
        X-server: where is it coming from.
    }
    - Remote Request: {
        Authorization: Basic <Base64 Encoded username:password>,
        Origin: <Host from which the request originates>,
        X-Request-User: <Full URL id of the author making the request>
    }
    

## Author
 
### All Authors

- GET: all authors on the server

```
GET api/authors/
or
GET /authors/
```

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "type": "author",
        "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
        "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
        "displayName": "vinen",
        "github": ""
    },
    {
        "type": "author",
        "id": "4e38f8a2-2cd2-45e9-b297-e1cd82198793",
        "url": "http://hermes-cmput404.herokuapp.com/author/4e38f8a2-2cd2-45e9-b297-e1cd82198793",
        "displayName": "bob",
        "github": ""
    }
]

```

### Single Author
- GET: a single author by their id

```
GET /api/author/{AUTHOR_ID}/
or
GET /author/{AUTHOR_ID}/
```

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "author",
    "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
    "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
    "displayName": "vinen",
    "github": ""
}

```
### Author Likes
- GET get list of authors likes
```
GET /api/author/{author_id}/liked
or
GET /author/{author_id}/liked
```
```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "summary": "vinenLikes your post",
        "type": "Like",
        "author": {
            "type": "author",
            "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "displayName": "vinen",
            "github": ""
        },
        "object": "f6933fc2-46b4-438b-86ae-da89e9deb402"
    },
    {
        "summary": "vinenLikes your post",
        "type": "Like",
        "author": {
            "type": "author",
            "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "displayName": "vinen",
            "github": ""
        },
        "object": "d809b92b-7f71-4e6f-bc50-4f2cf3ca8fd7"
    }
]
```

 ***



## Post 

### All posts
- GET: retrieves all posts
    - ?size=# to adjust page size
    - ?page=# to set page
    - size 10 default page size
- POST: creates a post

```
GET /api/posts/
or 
GET /posts/
```

```
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 2,
    "next": "http://127.0.0.1:8000/posts/?page=2",
    "previous": "",
    "posts": [
        {
            "type": "post",
            "id": "c6476707-8dcf-4791-8471-fc75f3ce039c",
            "title": "HELLO",
            "description": "#hello\r\n##hello\r\n###hello\r\n####hello\r\n#####hello",
            "author": {
                "type": "author",
                "id": "096938a4-da8a-4d9a-ab41-6ced23b6dd5e",
                "url": "http://hermes-cmput404.herokuapp.com/author/096938a4-da8a-4d9a-ab41-6ced23b6dd5e",
                "displayName": "vinen",
                "github": ""
            },
            "published": "2021-04-12T21:12:57.648096Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/markdown"
        },
        {
            "type": "post",
            "id": "980fa90e-84fb-4f61-a7aa-f3cd9e007dfa",
            "title": null,
            "description": "![](/media/markdown/upload/2021/04/12/8baff11e-4199-4df9-9bf5-eff48da2a4f3.png)\r\nMARIO IS A BEAUTIFUL MAN",
            "author": {
                "type": "author",
                "id": "096938a4-da8a-4d9a-ab41-6ced23b6dd5e",
                "url": "http://hermes-cmput404.herokuapp.com/author/096938a4-da8a-4d9a-ab41-6ced23b6dd5e",
                "displayName": "vinen",
                "github": ""
            },
            "published": "2021-04-12T21:19:45.570159Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/markdown"
        }
    ]
}
```

### Single Post
- GET: retrieve a single post by an author
- PUT: update the post if requesting author is the original post creator

```
GET /api/author/{AUTHOR_ID}/posts/{POST_ID}/
or
GET /author/{AUTHOR_ID}/posts/{POST_ID}/
``` 

```
HTTP 200 OK
Allow: GET, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "post",
    "items": {
        "type": "post",
        "id": "f6933fc2-46b4-438b-86ae-da89e9deb402",
        "title": "hello",
        "description": "asdklfjaiojefe",
        "author": {
            "type": "author",
            "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "displayName": "vinen",
            "github": ""
        },
        "published": "2021-04-16T01:58:51.197577Z",
        "visibility": "public",
        "unlisted": false,
        "categories": "text/plain"
    }
}


```
### Post Likes
- GET: List of likes for post
```
GET /api/author/{author_id}/posts/{post_id}/likes/
or
GET /author/{author_id}/posts/{post_id}/likes/
```
```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "summary": "vinenLikes your post",
        "type": "Like",
        "author": {
            "type": "author",
            "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
            "displayName": "vinen",
            "github": ""
        },
        "object": "f6933fc2-46b4-438b-86ae-da89e9deb402"
    }
]

```

## Followers
- GET: get followers of the author

```
GET /api/author/{author_id}/followers
or
GET /author/{AUTHOR_ID}/followers
``` 

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "followers",
    "items": [
        {
            "type": "author",
            "id": "4e38f8a2-2cd2-45e9-b297-e1cd82198793",
            "url": "http://hermes-cmput404.herokuapp.com/author/4e38f8a2-2cd2-45e9-b297-e1cd82198793",
            "displayName": "bob",
            "github": ""
        }
    ]
}

```
## Followers - Extended

- GET: checks if the foreign author is following

```
GET /api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
or
GET /author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
``` 
- DELETE: remove a follower
``` 
DELETE /api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
or
DELETE /author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
```
## Likes
- POST: send a like object to {author_id}
```
POST /author/{author_id}/inbox/ 
``` 
- GET a list of likes from other authors on author_id’s post post_id
``` 
GET /author/{author_id}/post/{post_id}/likes/
``` 
``` 
{
    "type": "likes",
    "items": [
        {
            "summary": "test2 Likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/b63da995-bdaf-428e-84de-28a7b96b2a41",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/b63da995-bdaf-428e-84de-28a7b96b2a41",
                "displayName": "test2",
                "github": ""
            },
            "object": "http://hermes-cmput404.herokuapp.com/author/b63da995-bdaf-428e-84de-28a7b96b2a41/posts/1f3b39fa-b00e-41c3-a34a-548e2aa36e06"
        },
        {
            "summary": "test3 Likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "displayName": "test3",
                "github": ""
            },
            "object": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c/posts/1f3b39fa-b00e-41c3-a34a-548e2aa36e06"
        }
    ]
}
``` 
## Liked
- GET list what public things author_id liked.
``` 
GET /author/{author_id}/liked
``` 
``` 
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "liked",
    "items": [
        {
            "summary": "test3 Likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "displayName": "test3",
                "github": ""
            },
            "object": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c/posts/1f3b39fa-b00e-41c3-a34a-548e2aa36e06"
        },
        {
            "summary": "test3 Likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "displayName": "test3",
                "github": ""
            },
            "object": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c/posts/6f3109c2-d51d-4677-960f-3cf69d46f5d8"
        },
        {
            "summary": "test3 Likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "displayName": "test3",
                "github": ""
            },
            "object": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c/posts/71de67bb-735a-4c23-b9a8-649aea6f0b12"
        }
    ]
}
``` 
## Inbox
- GET: if authenticated get a list of posts sent to {AUTHOR_ID}
```
GET /author/{author_id}/inbox/ 
``` 
- POST: send a post to the author
    - if the type is “follow” then add that follow is added to the author’s inbox to approve later
    - if the type is “like” then add that like to the author’s inbox
```
POST /author/{author_id}/inbox/ 
``` 
``` 
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "inbox",
    "author": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
    "items": [
        {
            "type": "post",
            "id": "5420acab-20b2-4055-abe6-a644e0600947",
            "title": "This is a friends only post.",
            "description": "Friends only post.",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/1e7e3969-1fa3-4f5a-b58c-03e411917ecb",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/1e7e3969-1fa3-4f5a-b58c-03e411917ecb",
                "displayName": "test1",
                "github": ""
            },
            "published": "2021-04-16T03:15:55.273988Z",
            "visibility": "friends",
            "unlisted": false,
            "categories": "text/plain"
        },
        {
            "type": "post",
            "id": "71de67bb-735a-4c23-b9a8-649aea6f0b12",
            "title": "A test3 post",
            "description": "Description is description.",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/971d4516-a208-4f65-a528-8bed1c18729c",
                "displayName": "test3",
                "github": ""
            },
            "published": "2021-04-16T02:16:59.991984Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/plain"
        },
        {
            "type": "post",
            "id": "6f3109c2-d51d-4677-960f-3cf69d46f5d8",
            "title": "A test2 post",
            "description": "Description is description",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/b63da995-bdaf-428e-84de-28a7b96b2a41",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/b63da995-bdaf-428e-84de-28a7b96b2a41",
                "displayName": "test2",
                "github": ""
            },
            "published": "2021-04-16T02:16:17.915623Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/plain"
        },
        {
            "type": "post",
            "id": "1f3b39fa-b00e-41c3-a34a-548e2aa36e06",
            "title": "This is a post.",
            "description": "This is description.",
            "author": {
                "type": "author",
                "id": "http://hermes-cmput404.herokuapp.com/author/1e7e3969-1fa3-4f5a-b58c-03e411917ecb",
                "host": "http://hermes-cmput404.herokuapp.com/",
                "url": "http://hermes-cmput404.herokuapp.com/author/1e7e3969-1fa3-4f5a-b58c-03e411917ecb",
                "displayName": "test1",
                "github": ""
            },
            "published": "2021-04-16T01:55:29.001988Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/plain"
        }
    ]
}
``` 
# BELOW NEEDS TO BE UPDATED, UNSURE IF THE SAME
```
HTTP 200 OK
Allow: GET, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "followers",      
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "displayName":"Lara Croft",
            "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "github": "http://github.com/laracroft"
        }
    ]
}
```

## Comments
- GET: get comments of the post
    - ?size=# to adjust page size
    - ?page=# to set page
    - size 10 default page size
```
GET /api/author/{author_id}/posts/{post_id}/comments 
or
GET /author/{author_id}/posts/{post_id}/comments 
``` 
- POST: if you post an object of “type”:”comment”, it will add your comment to the post
``` 
POST /api/author/{author_id}/posts/{post_id}/comments 
or 
POST /author/{author_id}/posts/{post_id}/comments 
```
```
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 1,
    "next": "",
    "previous": "",
    "comments": [
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
                "url": "http://hermes-cmput404.herokuapp.com/author/2b1f1774-c6a4-4a51-8ec3-ec6d75153b57",
                "displayName": "vinen",
                "github": ""
            },
            "comment": "sfwefwefwef",
            "contentType": "text/markdown",
            "published": "2021-04-16T02:31:21.264254Z",
            "id": "144b1b10-75d3-42f2-86e2-e156ed372222"
        }
    ]
}

```