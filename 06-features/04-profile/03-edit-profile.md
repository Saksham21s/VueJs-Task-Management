# Edit Profile

## Profile Editing Overview

The edit profile screen allows users to update their profile information, interests, and privacy settings.

```mermaid
flowchart TD
    EDIT[Edit Profile Screen] --> HERO[Edit Profile Hero<br/>Avatar + Background Image]
    EDIT --> FORM[Profile Form]
    EDIT --> INTERESTS[Interest Picker]
    EDIT --> PRIVACY[Privacy Section]
    EDIT --> DANGER[Danger Zone]

    FORM --> NAME[First Name / Last Name]
    FORM --> BIO[Bio / Description]
    FORM --> USERNAME[Username]
    FORM --> GENDER[Gender]
    FORM --> BIRTHDAY[Birthday]
    FORM --> LOCATION[Location]

    PRIVACY --> PRIV_ACCOUNT[Private Account Toggle]

    DANGER --> DELETE[Delete Account Modal]
```

## Form Fields

| Field | Type | Validation | API Key |
|-------|------|------------|---------|
| First Name | Text | Required | `first_name` |
| Last Name | Text | Required | `last_name` |
| Bio | TextArea | Max 500 chars | `description` |
| Username | Text | Unique, alphanumeric | `username` |
| Gender | Dropdown | Select from options | `gender` |
| Birthday | Date Picker | Past date | `birthdate` |
| Location | Searchable Dropdown | Select from regions | `location` |

## Avatar Picker

```typescript
const pickAvatar = async () => {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    allowsEditing: true,
    aspect: [1, 1],
    quality: 0.8,
  });

  if (!result.canceled) {
    // Upload the selected image
    const formData = new FormData();
    formData.append('profile_pic', {
      uri: result.assets[0].uri,
      type: 'image/jpeg',
      name: 'avatar.jpg',
    });
    await profileService.updateProfile(formData);
  }
};
```

## Interest Selector

The interest selector uses a searchable grid of interest tags. Users can search for specific interests and toggle them on/off.

## Account Deletion

Account deletion requires confirmation through a dedicated modal:

```typescript
const handleDeleteAccount = async () => {
  // Show confirmation modal
  // User must confirm
  // API call to delete account
  // Logout and clean up
  await authService.deleteAccount();
  logout();
};
```

## Related Documents

- For profile overview: [Profile Overview](./01-overview.md)
- For user profile display: [User Profile](./02-user-profile.md)
- For interests: [Interests System](./04-interests-system.md)
