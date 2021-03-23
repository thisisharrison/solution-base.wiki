## Frontend Routes

- `/*`
  - `Greeting`
  - `PostNotice`
  - `SessionForm`

- `/`
  - `Homepage`
    - `Hero`
    - `Search`
      - `Topic`
      - `PostType`
      - `Sorting`
    - `PostIndex`
      - `PostIndexItem`
        - `Rate`
        - `Bookmark`
    - `PostForm`

- `/post/:id`
  - `PostShowContainer`
    - `PostDetail`
      - `Rate`
      - `Bookmark`
  - `PostForm`
  - `CommentForm`
  - `CommentIndex`
    - `CommentIndexItem`
      - `Rate`
      - `CommentForm`

- `/topics:id`
  - `Hero`
    - `Bookmark`
  - `Search`
      - `Topic`
      - `PostType`
      - `Sorting`
  - `PostForm`
  - `PostIndex`
    - `PostIndexItem`
      - `Rate`
      - `Bookmark`
