# Posts System Overview

## Post Architecture

Posts are the primary content unit in the application. Each post can contain text, images, videos, hashtags, and mentions. The posts system handles creation, display, interaction, and moderation.

```mermaid
flowchart TD
    subgraph CREATION["Post Creation"]
        CREATE[CreatePost Screen]
        MEDIA[Media Picker]
        HASHTAG[Hashtag Suggestions]
        MENTION[Mention Suggestions]
        REGION[Region Selector]
    end

    subgraph DISPLAY["Post Display"]
        CARD[PostCard Component]
        DETAIL[PostDetail Screen]
        MEDIA_VIEW[Media Viewer / Video Player]
    end

    subgraph INTERACTIONS["Interactions"]
        LIKE[Like / Unlike]
        COMMENT[Comment System]
        SAVE[Save / Unsave]
        SHARE[Share Post]
        ECHO[Echo / Repost]
        REPORT[Report Post]
        HIDE[Hide User from Feed]
        DELETE[Delete Post]
    end

    subgraph COMMENTS["Comments"]
        ADD[Add Comment]
        REPLY[Reply to Comment]
        LIKE_C[Like Comment]
        DELETE_C[Delete Comment]
    end

    CREATE --> CARD
    CREATE --> DETAIL
    CARD --> DETAIL
    DETAIL --> INTERACTIONS
    DETAIL --> COMMENTS
    INTERACTIONS --> CARD
```

## Post Data Model

```typescript
interface Post {
  id: string;
  echo_post_id?: string;      // For echoed (reposted) posts
  post_text: string;
  post_images: PostImage[];   // Media attachments
  user: User;
  region_id?: string;
  created_at: string;

  // Interaction state
  is_liked_post: boolean;
  is_post_saved: boolean;
  total_likes: number;
  total_comments: number;

  // Content features
  hashtags: string[];
  mentions: string[];

  // Moderation
  is_flagged: boolean;
  is_hide_user_from_feed?: boolean;

  // Echo (repost)
  repost?: Post;              // Original post when this is a repost
}

interface PostImage {
  id: string;
  url: string;
  type: 'image' | 'video';
  width: number;
  height: number;
}
```

## Post API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `posts` | GET | Fetch home feed posts |
| `posts` | POST | Create a new post |
| `posts/{id}` | GET | Get post detail |
| `posts/{id}` | DELETE | Delete a post |
| `posts/update` | POST | Update a post |
| `posts/like` | POST | Like/unlike a post |
| `posts/{id}/save` | POST/DELETE | Save/unsave a post |
| `echo_posts` | POST | Echo (repost) a post |
| `posts/{id}/share-links` | GET | Get share links |
| `posts/flag-inappropriate/{id}` | POST | Report a post |
| `popular-feed` | GET | Get trending posts |
| `saved-posts` | GET | Get saved posts |

## Post Screens

| Screen | Description | Presentation |
|--------|-------------|--------------|
| CreatePostScreen | Full-screen post creation with media | `fullScreenModal` from bottom |
| PostDetailScreen | Post detail with comments | Stack screen with swipe-back |
| EditPost | Edit existing post | Same as CreatePost, prefilled |

## Post Components

| Component | Purpose | Location |
|-----------|---------|----------|
| PostCard | Feed list item | `posts/components/postCard/` |
| PostDetail* | Detail view sections | `posts/components/detail/` |
| PostActions | Like/save/share buttons | `posts/components/postCard/` |
| PostMedia | Image/video display | `posts/components/postCard/` |
| CommentItem | Individual comment | `posts/components/comment/` |
| CreatePostBar | Quick post input | `posts/components/CreatePost/` |
| HashtagSuggestions | Autocomplete | `posts/components/CreatePost/` |
| ShareModal | Share options sheet | `posts/components/modals/` |
| EchoModal | Repost dialog | `posts/components/modals/` |

## Related Documents

- For post creation: [Post Creation](./02-post-creation.md)
- For interactions: [Post Interactions](./03-post-interactions.md)
- For comments: [Comments System](./04-comments-system.md)
- For media: [Media Handling](./05-media-handling.md)
