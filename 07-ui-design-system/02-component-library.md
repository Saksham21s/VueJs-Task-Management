# Component Library

## Component Organization

Components are organized by atomic design principles into UI, Common, Skeletons, and Feature-specific categories.

```mermaid
flowchart TD
    COMP[Components] --> UI[UI Components]
    COMP --> COMMON[Common Components]
    COMP --> SKEL[Skeleton Components]
    COMP --> FEATURE[Feature Components]

    UI --> BUTTONS[Buttons]
    UI --> FORMS[Forms & Inputs]
    UI --> MODALS[Modals]
    UI --> NAV[Navigation]
    UI --> PICKERS[Pickers]
    UI --> DISPLAY[Display]
    UI --> FEEDBACK[Feedback]

    COMMON --> LAYOUT[Layouts]
    COMMON --> BOUNDARY[Error Boundaries]
    COMMON --> EMPTY[Empty States]
```

## UI Component Categories

| Category | Components | Purpose |
|----------|-----------|---------|
| Buttons | Button, GradientButton | Action triggers with loading states |
| Forms | Input, OTPInputRow, SearchBar, Toggle | User input elements |
| Modals | BaseModal, ActionModal, ImageViewerModal, VideoPlayerModal | Overlay dialogs |
| Navigation | Footer, TabArea, SubTabs, FourTabs | Navigation controls |
| Pickers | CalendarPicker, DatePicker, Dropdown, DropdownSelector, EmojiPicker, LocationSearchDropdown | Selection UIs |
| Display | Avatar, Badge, Card, Divider, ListItem, Typography, UserCard | Content display |
| Feedback | Toast, AnimatedCheck, AuthAlert, ThreeDotLoading, Shimmer | User feedback |

## Common Components

| Component | Purpose |
|-----------|---------|
| ScreenWrapper | Standard screen layout with safe area handling |
| BaseFeedLayout | Scrollable feed container with pull-to-refresh |
| BaseList | Generic list component |
| ErrorBoundary | Catches and displays React errors |
| CustomSplashScreen | Branded splash screen |
| EmptyState | Placeholder when no data |
| SearchEmptyState | Empty search results state |

## Related Documents

- For design tokens: [Design Tokens](./01-design-tokens.md)
- For responsive layout: [Responsive Layout](./03-responsive-layout-system.md)
- For skeleton loading: [Skeleton Loading](./04-skeleton-loading.md)
