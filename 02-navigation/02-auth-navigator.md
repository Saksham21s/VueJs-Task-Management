# Auth Navigator -- Guest Stack Flows

## Guest Stack Overview

The guest stack handles all screens that unauthenticated users see. It covers the complete authentication and onboarding journey -- from welcome screen through to profile setup completion.

```mermaid
flowchart TD
    START[App Launches - Not Authenticated] --> SPLASH[CustomSplashScreen]
    SPLASH --> L[Login Screen]

    L --> W[Welcome Screen]
    L --> FP[Forgot Password]

    W --> SU[Sign Up]

    SU --> VO[Verify OTP]

    VO --> EV[Email Verified]
    VO --> RV[Resend Verification - loops]
    VO --> RP[Reset Password flow]

    EV --> CP[Customize Profile]
    CP --> IB[Interests & Bio]
    IB --> FR[Follow Regions]
    FR --> SP[Search People]
    SP --> RS[Registration Success]
    RS --> MAIN[Redirect to Main App - Auth Stack]

    FP --> RP2[Reset Password]
    RP2 --> L

    style MAIN fill:#4CAF50,color:white
```

## Screen-by-Screen Breakdown

### 1. Login Screen

The entry point for returning users. Provides email/password authentication and a link to sign up.

**Capabilities:**
- Email and password input with validation
- Google OAuth social login
- Forgot password link
- ReCAPTCHA verification before submission
- Error display (field-level and general)
- Success animation before redirect

**Data Flow:**
```typescript
const useLoginForm = () => {
  const loginMutation = useLogin(
    (res) => {
      // On success: set token + user, navigate to main app
      setToken(token);
      setUser(userProfile);
      refreshProfile();
    },
    (err) => {
      // On error: extract field errors + general error
      setFieldErrors(getFieldErrors(err));
      setGeneralError(getErrorMessage(err));
    }
  );

  const handleLoginPress = () => {
    // Validate form locally first
    if (!formData.email) return setFieldErrors({ email: 'Required' });
    if (!formData.password) return setFieldErrors({ password: 'Required' });

    // Execute reCAPTCHA before API call
    captchaRef.current?.execute();
  };

  return {
    formData, fieldErrors, generalError,
    updateField, handleLoginPress, loading,
    handleGoogleLogin, googleLoading
  };
};
```

### 2. Welcome Screen

Displayed to first-time users. Serves as a landing page with app branding and a call-to-action to sign up.

- App logo and tagline
- "Create Account" button -> navigates to SignUp
- "Already have an account? Login" link -> navigates back to Login

### 3. Sign Up Screen

Registration form for new users. Collects basic profile information.

**Fields collected:**
- First name (required)
- Last name (required)
- Email address (required, validated)
- Password (minimum 8 characters)
- Confirm password (must match)
- Terms agreement checkbox

**Validation rules:**
```typescript
const handleSignUpPress = () => {
  if (!first_name) errors.first_name = 'First name is required';
  if (!last_name) errors.last_name = 'Last name is required';
  if (!email) errors.email = 'Email is required';
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email))
    errors.email = 'Invalid email address';
  if (!password) errors.password = 'Password is required';
  else if (password.length < 8) errors.password = 'Min 8 characters required';
  if (!confirm_password) errors.confirm_password = 'Confirmation required';
  else if (password !== confirm_password)
    errors.confirm_password = 'Passwords do not match';
  if (!agree) return setGeneralError('You must agree to the Terms & Privacy Policy');
};
```

### 4. Verify OTP Screen

Email verification via One-Time Password. Users receive a verification code at their registered email address.

**Flow:**
1. User enters 6-digit OTP code
2. Code is validated against the server
3. On success: user proceeds to onboarding
4. On failure: error message is shown, user can retry
5. User can request a new code via "Resend" button

**Key considerations:**
- OTP input uses individual digit fields for a polished UX
- Auto-submit when all digits are entered
- Resend cooldown to prevent abuse
- The OTP screen receives `userId` and `email` as navigation params

```typescript
// OTP verification API call
verifyEmail: (data: { userId: string; email: string; otp: string[] }) => {
  const url = ROUTES.AUTH.VERIFY_EMAIL(data.userId);
  return apiClient.post(url, {
    email: data.email,
    otp: data.otp,
  });
};
```

### 5. Email Verified Screen

A success screen shown after OTP verification. Displays a success animation and automatically redirects to the first onboarding step after a short delay.

### 6. Forgot & Reset Password

**Forgot Password Flow:**
1. User enters their email address
2. Backend sends a password reset link (not OTP)
3. Link contains a unique token in the URL

**Reset Password Flow:**
1. User opens the reset link (deep link into the app)
2. Token is extracted from the URL
3. User enters a new password
4. Password is submitted with the token for validation

### 7. Onboarding Wizard

The onboarding wizard is a multi-step flow that new users complete after email verification. It collects profile information and preferences to personalize the user's experience.

```mermaid
flowchart LR
    CP[Customize Profile<br/>Name, Bio, DOB, Gender] --> IB[Interests & Bio<br/>Select interest categories]
    IB --> FR[Follow Regions<br/>Select geographic regions]
    FR --> SP[Search People<br/>Discover users to follow]
    SP --> RS[Registration Success<br/>Onboarding complete]
```

**Step 1: Customize Profile**
- Profile photo upload (avatar picker)
- Birthday selection (date picker)
- Gender selection (dropdown)
- Bio/description text
- Location search

**Step 2: Interests & Bio**
- Browse interest categories fetched from the server
- Select multiple interests via toggle chips
- Each selection is sent to the server incrementally

```typescript
// Interest selection pattern
const useInterests = (userId: string) => {
  const [selectedIds, setSelectedIds] = useState<string[]>([]);

  const toggleInterest = (interestId: string) => {
    setSelectedIds(prev =>
      prev.includes(interestId)
        ? prev.filter(id => id !== interestId)
        : [...prev, interestId]
    );
    // Optionally persist to server on each toggle
  };

  return { selectedIds, toggleInterest };
};
```

**Step 3: Follow Regions**
- Show a hierarchical list of regions (continent -> country -> state)
- Users can select one or more regions to follow
- Selected regions personalize the user's regional feed
- Previously selected interests are shown for context

**Step 4: Search People**
- Users can search for other users to follow
- Builds the initial social graph
- Users can skip this step and come back later

**Step 5: Registration Success**
- Final confirmation screen with success animation
- Brief delay, then redirect to the main app
- User's token is now set, triggering the auth stack switch

### Profile Completion Detection

After onboarding, the app tracks whether the user has completed profile setup. This determines the initial route on subsequent launches:

```typescript
const isProfileComplete = !!(
  user?.is_profile_customized ||    // Flag from server
  user?.profile_complete ||          // Alternative flag
  (user?.current_step && Number(user.current_step) >= 3)  // Step-based tracking
);
```

If `isProfileComplete` is false, the user is redirected to `CustomizeProfile` instead of the main app, allowing them to resume onboarding from where they left off.

## Navigation State Between Auth and Guest

When the user logs in or out, the navigation stack changes completely. React Navigation handles this through the `key` prop on the Stack.Navigator:

```typescript
<Stack.Navigator
  key={isAuthenticated ? 'auth-stack' : 'guest-stack'}
  // Changing the key unmounts the previous stack and mounts the new one
>
```

This is critical because:
- It ensures no stale screens remain in the stack
- All state associated with the previous stack is cleaned up
- The transition is immediate, no animation between stacks

## Related Documents

- For the full navigation tree: [Routing Architecture](./01-routing-architecture.md)
- For post-auth navigation: [Main Navigator](./03-main-navigator.md)
- For auth state management: [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md)
- For authentication services: [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md)
