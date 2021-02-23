## Frontend Routes

- `/`
  - `Homepage`
    - `SearchContainer`
      - `FilterForm`
  - `FeedContainer`
    - `PostIndex`
      - `PostIndexItem`
        - `Rate`
        - `Bookmark`
  - `PostForm`

- `/login`
  - `SessionForm`

- `/signup`
  - `SessionForm`

- `/post/:id`
  - `PostShow`
  - `Rate`
  - `Bookmark`
  - `CommentForm`
  - `CommentIndex`
    - `CommentIndexItem`
      - `Rate`

- `/post/:id/edit`
  - `PostForm`

- `/topics`
  - `Splash` (maybe Topic Detail)
  - `Bookmark`

- `/topics:id`
  - `Bookmark`
  - `SearchContainer`
    - `FilterForm`
  - `FeedContainer`
    - `PostIndex`
      - `PostIndexItem`
        - `Rate`
        - `Bookmark`
  - `PostForm`
