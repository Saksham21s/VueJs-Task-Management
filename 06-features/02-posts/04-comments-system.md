# Comments System

## Comment Architecture

Comments are displayed within the Post Detail screen. Each post has a list of comments that can be paginated. Comments support threaded replies up to one level deep.

```mermaid
flowchart TD
    POST[Post Detail Screen] --> COMMENTS[Comments Section]
    COMMENTS --> LIST[Comment List]
    LIST --> ITEM[Comment Item]
    ITEM --> REPLIES[Replies]
    REPLIES --> REPLY[Reply Item]

    COMMENTS --> INPUT[Comment Input]
    INPUT --> SUBMIT[Submit Comment]
    SUBMIT --> API[POST /comments]

    ITEM --> LIKE[Like Comment]
    LIKE --> API2[POST /comments/like]

    ITEM --> DELETE[Delete Comment]
    DELETE --> API3[DELETE /comments/{id}]

    ITEM --> REPLY_BTN[Reply Button]
    REPLY_BTN --> INPUT
```

## Comment Data Model

```typescript
interface Comment {
  id: string;
  post_id: string;
  user: User;
  comment: string;
  created_at: string;
  level: number;            // 1 = top-level, 2 = reply
  parent_id?: string;       // ID of parent comment (for replies)
  is_liked: boolean;
  total_likes: number;
  replies?: Comment[];      // Nested replies
}
```

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `posts/{id}` | GET | Fetch post with comments |
| `comments` | POST | Add a comment |
| `comments/like` | POST | Like/unlike a comment |
| `comments/{id}` | DELETE | Delete a comment |

## Comment Creation

```typescript
const addComment = ({ postId, comment, parentId = null, level = 1 }) => {
  const payload = { post_id: postId, comment, level };
  if (parentId) payload.parent_id = parentId;

  return apiClient.post(ROUTES.POSTS.ADD_COMMENT(), payload);
};
```

## Comment UI Components

| Component | Purpose |
|-----------|---------|
| CommentItem | Individual comment display with user avatar, name, text, timestamp, and actions |
| CommentActions | Like, reply, and delete action buttons |
| CommentInputForm | Text input for adding a new comment or reply |
| CommentReplies | Container for threaded replies |

## Comment Input Flow

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant PostDetail

    User->>Screen: Types comment text
    Screen->>PostDetail: setReplyTo(null) for top-level

    User->>Screen: Taps reply on a comment
    Screen->>PostDetail: setReplyTo(commentId, username)
    Screen->>User: Shows "@username" in input

    User->>Screen: Taps post button
    Screen->>API: POST /comments
    API-->>Screen: Comment created

    Screen->>Screen: Clear input, refresh comments
    Screen->>User: New comment visible
```

## Related Documents

- For posts overview: [Posts Overview](./01-overview.md)
- For post interactions: [Post Interactions](./03-post-interactions.md)
