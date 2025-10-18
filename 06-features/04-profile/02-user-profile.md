# User Profile

## Profile Display

The user profile displays profile information, social stats, and content organized into three tabs.

```mermaid
flowchart TD
    PROFILE[Profile Screen] --> HEADER[Profile Header]
    PROFILE --> TABS[Tab Navigation]
    PROFILE --> ACTIONS[Action Buttons]

    HEADER --> AVATAR[Avatar Image]
    HEADER --> NAME[Full Name + Username]
    HEADER --> BIO[Bio / Description]
    HEADER --> STATS[Stats Row]

    STATS --> POSTS[Posts Count]
    STATS --> FOLLOWERS[Followers Count]
    STATS --> FOLLOWING[Following Count]

    TABS --> TAB_P[Posts Tab - Grid View]
    TABS --> TAB_I[Images Tab - Grid View]
    TABS --> TAB_V[Videos Tab - Grid View]

    ACTIONS --> FOLLOW[Follow / Unfollow]
    ACTIONS --> MESSAGE[Send Message]
    ACTIONS --> REPORT[Report / Block]
```

## Tab Navigation

The profile has three tabs:

| Tab | Content | API Endpoint |
|-----|---------|-------------|
| Posts | All post types in grid | `GET /user/{id}/posts` |
| Images | Image-only posts in grid | `GET /users/{id}/posts/images` |
| Videos | Video-only posts in grid | `GET /users/{id}/posts/videos` |

```typescript
const useProfileTabs = (userId: string) => {
  const [activeTab, setActiveTab] = useState<'posts' | 'images' | 'videos'>('posts');

  const queries = {
    posts: useInfiniteQuery({
      queryKey: ['profile', userId, 'posts'],
      queryFn: ({ pageParam }) => postsService.getUserPosts(userId, 'all', pageParam),
    }),
    images: useInfiniteQuery({
      queryKey: ['profile', userId, 'images'],
      queryFn: ({ pageParam }) => postsService.getUserPosts(userId, 'images', pageParam),
    }),
    videos: useInfiniteQuery({
      queryKey: ['profile', userId, 'videos'],
      queryFn: ({ pageParam }) => postsService.getUserPosts(userId, 'videos', pageParam),
    }),
  };

  return { activeTab, setActiveTab, queries };
};
```

## Network Modals

Tapping the followers or following count opens a modal showing the user list:

```typescript
const NETWORK_ROUTES = {
  CONNECTIONS: (id: string) => `users/${id}/network/connections`,
  FOLLOWERS: (id: string) => `users/${id}/network/followers`,
  FOLLOWING: (id: string) => `users/${id}/network/followings`,
};
```

## Profile Actions

| Action | Behavior |
|--------|----------|
| Follow | Send follow request via API, optimistic update |
| Unfollow | Remove follow, optimistic update |
| Message | Navigate to ChatRoom with this user |
| Report | Open report dialog, send to moderation |
| Block | Block user, remove from feed and interactions |

## Skeleton Loading

The profile screen shows skeleton placeholders while data loads:

- ProfileSkeleton: For the header area
- ProfileGridSkeleton: For the posts grid
- ProfileDetailSkeleton: For detail view

## Related Documents

- For profile overview: [Profile Overview](./01-overview.md)
- For editing: [Edit Profile](./03-edit-profile.md)
- For connections: [Connections System](../07-connections/01-connections-system.md)
