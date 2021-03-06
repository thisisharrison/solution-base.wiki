```js
// TBD Work in Progress
{
  entities: {
    current_user: {
      1: {
        id: 1
      },
      bookmarks: {
        topics: [1],
        posts: [1]
      }
    }
    posts: {
      1: {
        id: 1,
        title, 
        text,
        author: {id: 300, username: "Pete"}
        votes,
        hasVoted,
        hasBookmarked,
        comments: {
          1: {
            id: 1,
            author: {id: 300, username: "Pete"}
            ...
          }
        }
      }
    },
    comments: {
      1: {
        author: {id: 1, username: "Pete"}
        body: "..."
        id: 1
        parent_comment_id: null
        postId: 1,
        votes,
        hasVoted
      }
    },
    topics: {
      1: {
        name: 
        description:
        posts: [
          {...}
        ],
        hasBookmarked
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
  }, 
  errors: {
    session,
    posts,
    comments
  }
}
```