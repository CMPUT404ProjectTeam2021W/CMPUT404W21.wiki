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
```

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "type": "author",
        "id": "85eaa5db-a796-44c4-a050-a8f03b8f3b1c",
        "url": "http://hermes-cmput404.herokuapp.com/author/85eaa5db-a796-44c4-a050-a8f03b8f3b1c",
        "displayName": "team14",
        "github": ""
    },
    {
        "type": "author",
        "id": "4a09a0f2-02f4-477f-a07e-663e13420eed",
        "url": "http://hermes-cmput404.herokuapp.com/author/4a09a0f2-02f4-477f-a07e-663e13420eed",
        "displayName": "oasis",
        "github": ""
    },
    {
        "type": "author",
        "id": "f99e8799-b555-405f-9adb-8c22249c6d47",
        "url": "http://hermes-cmput404.herokuapp.com/author/f99e8799-b555-405f-9adb-8c22249c6d47",
        "displayName": "admin",
        "github": ""
    }
]

```

### Single Author
- GET: a single author by their id

```
GET /api/author/{AUTHOR_ID}/
```

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "author",
    "id": "85eaa5db-a796-44c4-a050-a8f03b8f3b1c",
    "url": "http://hermes-cmput404.herokuapp.com/author/85eaa5db-a796-44c4-a050-a8f03b8f3b1c",
    "displayName": "team14",
    "github": ""
}
```


 ***



## Post 

### All posts
- GET: retrieves all posts
- POST: creates a post

```
GET /api/posts/
```

```
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "post",
    "items": [
        {
            "type": "post",
            "id": "29964072-c7be-4f32-b5c2-ee8d1b0bc1dd",
            "title": "hello",
            "description": "we have created a post",
            "author": {
                "type": "author",
                "id": "f99e8799-b555-405f-9adb-8c22249c6d47",
                "url": "http://hermes-cmput404.herokuapp.com/author/f99e8799-b555-405f-9adb-8c22249c6d47",
                "displayName": "admin",
                "github": ""
            },
            "published": "2021-04-01T15:32:57.285789Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/plain"
        },
        {
            "type": "post",
            "id": "1509142c-abd9-4abe-89dc-6f81856d2ad9",
            "title": "new unlisted post",
            "description": "this should be unlisted too",
            "author": {
                "type": "author",
                "id": "f99e8799-b555-405f-9adb-8c22249c6d47",
                "url": "http://hermes-cmput404.herokuapp.com/author/f99e8799-b555-405f-9adb-8c22249c6d47",
                "displayName": "admin",
                "github": ""
            },
            "published": "2021-04-01T15:33:35.734894Z",
            "visibility": "public",
            "unlisted": true,
            "categories": "text/plain"
        },
        {
            "type": "post",
            "id": "482c5299-04cc-4806-a632-9ea2c098c3b1",
            "title": "dnsk",
            "description": "changed",
            "author": {
                "type": "author",
                "id": "f99e8799-b555-405f-9adb-8c22249c6d47",
                "url": "http://hermes-cmput404.herokuapp.com/author/f99e8799-b555-405f-9adb-8c22249c6d47",
                "displayName": "admin",
                "github": ""
            },
            "published": "2021-04-01T15:33:47.800464Z",
            "visibility": "public",
            "unlisted": false,
            "categories": "text/plain"
        }
    ]
}
```

### Single Post
- GET: retrieve a single post by an author
- PUT: update the post if requesting author is the original post creator

```
GET /api/author/{AUTHOR_ID}/posts/{POST_ID}/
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
        "id": "1509142c-abd9-4abe-89dc-6f81856d2ad9",
        "title": "new unlisted post",
        "description": "this should be unlisted too",
        "author": {
            "type": "author",
            "id": "f99e8799-b555-405f-9adb-8c22249c6d47",
            "url": "http://hermes-cmput404.herokuapp.com/author/f99e8799-b555-405f-9adb-8c22249c6d47",
            "displayName": "admin",
            "github": ""
        },
        "published": "2021-04-01T15:33:35.734894Z",
        "visibility": "public",
        "unlisted": true,
        "categories": "text/plain"
    }
}


```

## Friends
- GET: get friends of the author

```
GET /api/author/{author_id}/friends
``` 

```
HTTP 200 OK
Allow: GET, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "type": "friends",
    "items": [
        {
            "type": "author",
            "id": "4ff160d0-642a-4703-9cef-377d5c539348",
            "url": "localhost:8000/author/4ff160d0-642a-4703-9cef-377d5c539348",
            "displayName": "test2",
            "github": ""
        }
    ]
}

```

## Followers
- GET: get a list of authors who are their followers

```
GET /api/author/{AUTHOR_ID}/followers
``` 
- DELETE: remove a follower
``` 
DELETE /api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
```
- GET: check if follower
```
GET /api/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}
```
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

```
GET /api/author/{author_id}/posts/{post_id}/comments 
``` 
- POST: if you post an object of “type”:”comment”, it will add your comment to the post
``` 
POST /api/author/{author_id}/posts/{post_id}/comments 
```
```
HTTP 200 OK
Allow: GET, PUT, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
{
    "type":"comments"
    "items":[
        {
            "type":"comment",
	          "author":{
                "type":"author",
	              # ID of the Author (UUID)
                "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                # url to the authors information
                "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
	              "host":"http://127.0.0.1:5454/",
	              "displayName":"Greg Johnson",
	              # HATEOS url for Github API
	              "github": "http://github.com/gjohnson"
            }
            "comment":"Sick Olde English",
            "contentType":"text/markdown",
            # ISO 8601 TIMESTAMP
            "published":"2015-03-09T13:07:04+00:00",
            # ID of the Comment (UUID)
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2- 
       eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c",
       }
    ]
}

```
