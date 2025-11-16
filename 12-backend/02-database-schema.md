# Database Schema

## Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ Post : creates
    User ||--o{ Comment : writes
    User ||--o{ Like : gives
    User ||--o{ Follow : follows
    User ||--o{ Message : sends
    User ||--o{ Notification : receives
    User }o--o{ Interest : has
    User }o--o{ Region : follows

    Post ||--o{ Comment : has
    Post ||--o{ Like : receives
    Post ||--o{ PostImage : contains
    Post ||--o{ Echo : "is reposted by"
    Post }o--o{ Hashtag : tagged_with
    Post }o--o{ Region : "tagged in"

    Comment ||--o{ Comment : "is reply to"

    Region }o--o{ Region : "parent of"

    User ||--o{ PushToken : "has device"
    User ||--o{ Report : "makes"
    User ||--o{ Block : blocks
```

## Key Data Models

| Model | Key Fields | Relationships |
|-------|-----------|---------------|
| User | id, email, name, password_hash, profile_data | Posts, Comments, Likes, Follows |
| Post | id, user_id, text, region_id, created_at | Comments, Likes, Images, Hashtags |
| Comment | id, post_id, user_id, text, parent_id | User, Post, Replies |
| Like | id, user_id, post_id | User, Post |
| Follow | id, follower_id, following_id | User (follower), User (following) |
| Message | id, sender_id, receiver_id, room_id, text | User, Conversation |
| Notification | id, user_id, type, target_id, is_read | User |
| Region | id, name, parent_id, type | Parent Region, Posts |
| Interest | id, name, category | Users |
| Hashtag | id, name | Posts |

## Related Documents

- For API design: [API Design](./01-api-design.md)
- For the data flow: [Layer Architecture](../01-architecture/02-layer-architecture.md)
