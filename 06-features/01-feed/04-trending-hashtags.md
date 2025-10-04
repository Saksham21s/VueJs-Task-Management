# Trending and Hashtags

## Why Hashtags Exist

Hashtags are a user-generated content organization system. They allow anyone to categorize their post with a topic label, and anyone to discover all posts about that topic. Before hashtags, content discovery on social platforms required either:

- Following specific users and hoping they post about topics you care about
- Relying on platform algorithms to guess what you want to see

Hashtags give control back to users. They are a democratic, bottom-up way to organize content.

```mermaid
flowchart TD
    subgraph CREATION["Post Creation"]
        A[User writes post] --> B[Adds #technology hashtag]
        B --> C[Post published with tag]
    end

    subgraph DISCOVERY["Content Discovery"]
        D[User taps #technology] --> E[See ALL posts with this tag]
        F[User searches #technology] --> E
        G[Trending section shows #technology] --> E
    end

    subgraph NETWORK["Network Effects"]
        E --> H[More posts with tag = more visibility]
        H --> I[More users use tag]
        I --> J[Tag becomes trending]
    end

    C --> H
```

## Trending vs. Popular: The Algorithm Design

A common mistake in social platforms is confusing "popular" with "trending." They are fundamentally different concepts:

- **Popular**: Content with the highest total engagement (likes + comments + shares). Popular content tends to stay at the top for a long time because it accumulates engagement over its lifetime.

- **Trending**: Content with the highest engagement velocity (engagement per unit of time). Trending content captures what is happening RIGHT NOW, even if it has not accumulated a large total yet.

```mermaid
sequenceDiagram
    participant Time
    participant PostA
    participant PostB
    participant Algorithm

    Note over PostA: Created 2 days ago, 1000 likes
    Note over PostB: Created 10 minutes ago, 50 likes

    Time->>Algorithm: Calculate trending score

    Algorithm->>PostA: Engagement rate = 1000 / 48 hours = 21 likes/hour
    Algorithm->>PostB: Engagement rate = 50 / 0.17 hours = 294 likes/hour

    Note over Algorithm: Post B has HIGHER velocity despite lower total

    Algorithm->>Algorithm: Apply time decay (older posts weighted down)
    Algorithm->>Algorithm: Apply regional weighting if user has preferences

    Time-->>Algorithm: Rank hashtags by trending score

    Note over Algorithm: #tech (Post B) ranks higher than #popular (Post A)
```

The trending algorithm considers three factors:

### 1. Engagement Velocity

Velocity measures how fast engagement is happening, not how much has happened. A post getting 50 likes in 10 minutes has higher velocity than a post getting 1000 likes over 48 hours. Velocity captures what is exciting right now.

### 2. Time Decay

Past engagement matters less than recent engagement. A time decay function gradually reduces the weight of older engagement. This ensures trending content is always fresh. Without time decay, the same popular posts would stay at the top forever.

### 3. Regional Relevance

The user's selected regions influence trending scores. A hashtag trending in the user's region gets a boost over a hashtag trending elsewhere. This makes trending locally relevant rather than globally generic.

## The Hashtag Lifecycle

```mermaid
flowchart LR
    BIRTH[Hashtag created] --> GROWTH[Users adopt it]
    GROWTH --> PEAK[Trending phase - highest velocity]
    PEAK --> DECLINE[Velocity drops]
    DECLINE --> DORMANT[Archived - searchable but not trending]
    DORMANT --> GROWTH[Can resurge if new content appears]
```

This lifecycle is natural. Most hashtags follow this pattern: they are created, grow as more users adopt them, peak when they trend, then gradually fade. Understanding this lifecycle helps platform designers build better discovery tools.

## How Users Interact with Hashtags

Hashtags are integrated throughout the application:

| Touchpoint | What Happens | Why It Matters |
|------------|-------------|----------------|
| Post Creation | Autocomplete suggests hashtags while typing | Lowers friction to using hashtags |
| Post Display | Hashtags are tappable links in the post | Makes discovery effortless |
| Trending Feed | Shows trending hashtags with post previews | Surface what is popular now |
| Search | Search for any hashtag by name | Find specific topics |
| Hashtag Feed | Dedicated page showing all posts with a tag | Deep exploration of a topic |

## Related Documents

- For feed overview: [Feed Overview](./01-overview.md)
- For post creation with hashtags: [Post Creation](../02-posts/02-post-creation.md)
- For search system: [Search System](../06-search/01-search-system.md)
