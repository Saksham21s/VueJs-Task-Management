# Profile System Overview

## Profile Architecture

The profile system covers user profile display, editing, interests management, and privacy settings. Each user has a public profile and a private edit interface.

```mermaid
flowchart TD
    subgraph VIEW["Profile View"]
        HEADER[Profile Header<br/>Avatar, Name, Bio, Stats]
        TABS[Tab Navigation<br/>Posts | Images | Videos]
        GRID[Post Grid]
        NETWORK[Network Modal<br/>Followers / Following]
        ACTIONS[Profile Actions<br/>Follow / Unfollow / Report]
    end

    subgraph EDIT["Profile Edit"]
        FORM[Edit Form<br/>Name, Bio, Avatar]
        INTERESTS[Interest Selector]
        PRIVACY[Privacy Settings]
        DELETE[Delete Account]
    end

    subgraph QUERIES["Data Fetching"]
        DETAIL[useUserProfileDetail]
        EDITS[useEditProfile]
        INTEREST[useInterests]
    end

    VIEW --> QUERIES
    EDIT --> QUERIES
    HEADER --> NETWORK
    HEADER --> ACTIONS
    TABS --> GRID
```

## Profile Screens

| Screen | Description | Presentation |
|--------|-------------|--------------|
| UserProfileDetailScreen | View another user's profile | Stack screen with swipe-back |
| EditProfileScreen | Edit own profile | Stack screen |

## Profile Data

```typescript
interface UserProfile {
  id: string;
  echo_user_id: string;
  first_name: string;
  last_name: string;
  full_name: string;
  username: string;
  email: string;
  bio: string;
  profile_pic: string;
  bg_image: string;
  gender: string;
  birthdate: string;
  interests: Interest[];

  // Social stats
  followers_count: number;
  following_count: number;
  posts_count: number;
  is_following: boolean;
  is_connection: boolean;
}
```

## Profile Edit

Profile editing includes avatar/photo updates with image picker, bio and personal information, interest selection with searchable tags, privacy settings, username changes, and account deletion.

## Related Documents

- For profile display: [User Profile](./02-user-profile.md)
- For editing: [Edit Profile](./03-edit-profile.md)
- For interests: [Interests System](./04-interests-system.md)
