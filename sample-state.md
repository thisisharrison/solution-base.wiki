```js
// TBD Work in Progress
{
  entities: {
    posts: {
      1: {
        id: 1,
        title, 
        text,
        author_id, 
        author_name,
        rating,
        bookmarked,
        comments: {
          1: {
            id: 1,
            author_id: 1,
            author_name
          }
        }
      }
    }
  },
  ui: {
    loading: {},
    prompts: {},
    search: {
      sortBy,
      filter: {
        topic,
        solutionsOnly,
      }
    }
  },
  session: {
    user: currentUserId
  }
}
```