# Registration and Onboarding Flow

## Onboarding Wizard Overview

After email verification, new users complete a 5-step onboarding wizard. This wizard collects profile information, interests, location preferences, and initial social connections.

```mermaid
flowchart LR
    START[Email Verified] --> STEP1[Step 1: Customize Profile]
    STEP1 --> STEP2[Step 2: Interests & Bio]
    STEP2 --> STEP3[Step 3: Follow Regions]
    STEP3 --> STEP4[Step 4: Search People]
    STEP4 --> STEP5[Step 5: Registration Success]
    STEP5 --> MAIN[Main App]

    STEP1 -.->|"Skip"| STEP2
    STEP2 -.->|"Skip (not recommended)"| STEP3
    STEP3 -.->|"Skip"| STEP4
    STEP4 -.->|"Skip"| STEP5
```

## Step 1: Customize Profile

The user sets up their public profile with personal information.

**Data collected:**
- Profile photo (avatar image picker)
- Bio / description (text)
- Birthday / date of birth (date picker)
- Gender (dropdown selection)
- Location (searchable dropdown)

**API endpoint:** `POST /api/auth/profile/customize/{userId}`

```typescript
const useProfileForm = (userId: string) => {
  const [profileData, setProfileData] = useState({
    bio: '',
    birthdate: null,
    gender: null,
    location: null,
  });

  const updateProfile = async () => {
    const res = await apiClient.post(
      ROUTES.PROFILE.CUSTOMIZE(userId),
      profileData
    );
    return res.data;
  };

  return { profileData, setProfileData, updateProfile };
};
```

## Step 2: Interests & Bio

Users select their interests from categories provided by the server. Interest selection shapes the content they see in their feed.

**Data flow:**
1. Fetch interest categories from server: `GET /interests`
2. Display categories as selectable chips/tags
3. Track selected interests in local state
4. Optionally persist each selection to the server

```typescript
const useInterests = (userId: string) => {
  const [interests, setInterests] = useState<Interest[]>([]);
  const [selectedIds, setSelectedIds] = useState<string[]>([]);

  // Fetch available interests
  const { data } = useQuery({
    queryKey: ['interests'],
    queryFn: () => authService.getInterestCategories(userId),
  });

  const toggleInterest = (interestId: string) => {
    setSelectedIds(prev =>
      prev.includes(interestId)
        ? prev.filter(id => id !== interestId)
        : [...prev, interestId]
    );
  };

  const saveInterests = async () => {
    await apiClient.post(ROUTES.PROFILE.INTERESTS(userId), {
      interests: selectedIds,
    });
  };

  return { interests: data, selectedIds, toggleInterest, saveInterests };
};
```

## Step 3: Follow Regions

Users select geographic regions to follow. The regions they follow determine the content in their regional feed.

**Region hierarchy:**
```
Continent (e.g., Asia)
  -> Country (e.g., India)
    -> State (e.g., Maharashtra)
      -> City (e.g., Mumbai)
```

Users can select at any level of the hierarchy. Selecting a parent region includes all child regions.

**API endpoints:**
- `GET /regions` -- List all regions
- `POST /regions/follow` -- Follow a region
- `POST /regions/unfollow` -- Unfollow a region

## Step 4: Search People

Users search for and follow other users to build their initial social graph. This step creates the first connections that power the home feed.

```mermaid
flowchart TD
    INPUT[Search bar] --> QUERY[Search API /users]
    QUERY --> RESULTS[User list results]
    RESULTS --> SELECT[Tap "Follow"]
    SELECT --> API[POST /follow-user]
    API --> DONE[User is now followed]
    DONE --> INPUT
```

If the user does not want to search for people, they can skip this step and come back later via the search feature.

## Step 5: Registration Success

Final confirmation step. Shows a success animation and a brief message before redirecting to the main app.

- Duration: 2-3 seconds
- Animation: Check mark / success icon
- Action: Automatic redirect to Main screen

## Profile Completion Tracking

The app tracks whether the user has completed onboarding. This determines the initial route on subsequent launches.

```typescript
const isProfileComplete = !!(
  user?.is_profile_customized ||    // Server flag: profile customization done
  user?.profile_complete ||          // Server flag: all steps done
  (user?.current_step && Number(user.current_step) >= 3)  // Step-based progress
);
```

If `isProfileComplete` is false, the user is redirected to the first incomplete onboarding step instead of the main app. This resume capability is critical for users who close the app mid-onboarding.

## Onboarding Flow State Management

The onboarding flow state is managed through a combination of:
1. **Server-side state**: Each step's data is saved to the server as the user progresses
2. **Client-side state**: Form inputs are managed locally via useState
3. **Navigation state**: The RootNavigator tracks which step the user should see

```typescript
// RootNavigator determines initial route
initialRouteName={
  isAuthenticated
    ? (isProfileComplete ? 'Main' : 'CustomizeProfile')
    : 'Login'
}
```

## Related Documents

- For auth flow overview: [Auth Flow Overview](./01-auth-flow-overview.md)
- For session management: [Session Restore Flow](./04-session-restore-flow.md)
- For region management: [Regional Feed](../06-features/01-feed/03-regional-feed.md)
- For profile editing: [Edit Profile](../06-features/04-profile/03-edit-profile.md)
