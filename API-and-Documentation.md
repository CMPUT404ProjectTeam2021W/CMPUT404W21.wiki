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


 ***



## Post 

### All posts
- GET: retrieves all posts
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

## followers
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
