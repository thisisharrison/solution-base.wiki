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
      },
      votes: {
        posts,
        comments
      }
    },
    posts: {
      1: {
        id: 1,
        title, 
        text,
        author: {id: 300, username: "Pete"}
        votes,
        hasVoted,
        hasBookmarked,
        commentIds: [1]
      },
      postOrder,
      new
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
    },
    topicNames
  },
  filter: {
    topic: {
      sort,
      post_type
    },
    homepage: {
      sort,
      post_type
    }
  },
  ui: {
    greeting: {
      demo, 
      info
    }
    notice: {
      post
    }
    loading: {
      indexLoading,
      itemLoading
    },
    modal: {
      postEdit,
      postNew,
      postPreview,
      sessionForm
    },
    comments: {
      replyFormOpen,
      newFormOpen,
      editFormOpen
    }
  },
  session: {
    user: currentUserId
  }, 
  errors: {
    session,
    post,
    comment
  }
}
```