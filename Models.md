Models for this project [here](https://docs.google.com/document/d/1wuC0pLCspSAC6NjifyK3u2r0CGcX04cBXHzB7UNzC1U/edit#)


## Author

```
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    url = models.CharField(max_length=200, null=True, blank=True)
    github = models.URLField(default='', blank=True)
    friends = models.TextField(default='')
    following = models.ManyToManyField("self", symmetrical=False, blank=True, related_name="followers+")
    followers = models.ManyToManyField("self", symmetrical=False, blank=True, related_name="following+")
    

```

## Post

```
        ACCESS_PUBLIC = 'public'
        ACCESS_PRIVATE = 'private'
        ACCESS_FRIENDS = 'friends'
        CATEGORY_PLAIN = 'text/plain'
        CATEGORY_IMAGE = 'text/image'
        CATEGORY_MARKDOWN = 'text/markdown'
        visibility_choices = [
            (ACCESS_PUBLIC, 'Public'),
            (ACCESS_PRIVATE, 'Private'),
            (ACCESS_FRIENDS, 'Friends Only'),
        ]
        categories_choices = [
        (CATEGORY_PLAIN, 'text/plain'),
        (CATEGORY_IMAGE, 'text/image'),
        (CATEGORY_MARKDOWN, 'text/markdown')
        ]
        id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
        # description = models.CharField(widgets=forms.Textarea, max_length=140, null=True, blank=True)
        title = models.CharField(max_length=140, null=True, blank=True)
        description = models.TextField(max_length=140, null=True, blank=True)
        visibility = models.CharField(max_length=140, choices=visibility_choices, default=ACCESS_PUBLIC)
        unlisted = models.BooleanField(default=False)
        author = models.ForeignKey(Author, on_delete=models.CASCADE)
        published = models.DateTimeField(auto_now_add=True)
        categories = models.CharField(max_length=140, choices=categories_choices, default=CATEGORY_PLAIN)
        origin = models.CharField(max_length=200, default="https://hermes-cmput404.herokuapp.com/")
        likes = models.ManyToManyField(Author, symmetrical=False, blank=True, related_name="posts+")
        shared_by = models.ManyToManyField(Author, symmetrical=False, blank=True, related_name="shared")

```
## Comment

```

    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False, blank=False)
    post = models.ForeignKey(Post, related_name='CommentPost', on_delete=models.CASCADE)
    author = models.ForeignKey(Author, related_name='authorComment', on_delete=models.CASCADE)
    comment = models.TextField(default="")
    published = models.DateTimeField(auto_now=True)

```

## Server 

```
    id = models.AutoField(primary_key=True, editable=False, blank=False)
    hostname = models.CharField(max_length=200, null=True, blank=True)
    username = models.CharField(max_length=200, null=True, blank=True)
    password = models.CharField(max_length=200, null=True, blank=True)

```
