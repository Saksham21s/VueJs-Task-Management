# Authentication Flow Overview

## Auth System Architecture

The application supports two authentication methods: email/password registration and Google OAuth. Both methods produce a JWT token that is stored securely and used for all subsequent API requests.

```mermaid
flowchart TD
    START[App Cold Start] --> RESTORE{Token in SecureStore?}

    RESTORE -->|Yes| VALIDATE[GET /user?basic_info=1]
    VALIDATE -->|200 OK| AUTH[Authenticated - Main App]
    VALIDATE -->|401| LOGOUT[Force Logout]

    RESTORE -->|No| UNAUTH[Unauthenticated - Login Screen]

    subgraph LOGIN["Login Methods"]
        EMAIL[Email & Password Login]
        GOOGLE[Google OAuth Login]
    end

    UNAUTH --> EMAIL
    UNAUTH --> GOOGLE

    subgraph REG["Registration Flow"]
        SIGNUP[Sign Up Form]
        SIGNUP --> OTP[Verify OTP]
        OTP --> ONBOARD[Onboarding Wizard]
        ONBOARD --> AUTH
    end

    EMAIL --> AUTH
    GOOGLE --> AUTH

    subgraph ONBOARDING["Onboarding Steps"]
        CP[Customize Profile]
        IB[Interests & Bio]
        FR[Follow Regions]
        SP[Search People]
        DONE[Registration Success]
    end

    ONBOARD --> CP
    CP --> IB
    IB --> FR
    FR --> SP
    SP --> DONE
    DONE --> AUTH
```

## Two Authentication Methods

| Method | Flow | When to Use |
|--------|------|-------------|
| Email & Password | User fills form -> reCAPTCHA -> POST /auth/login -> JWT returned | All users. Required for full account management |
| Google OAuth | Browser-based OAuth -> access token -> POST /auth/google/login -> JWT returned | Quick signup, users with Google accounts |

## Key API Endpoints

| Endpoint | Method | Purpose | Request Body | Response |
|----------|--------|---------|-------------|----------|
| `auth/login` | POST | Email/password authentication | `{ email, password, timezone, g-recaptcha-response }` | `{ token, user }` |
| `/api/auth/register` | POST | New user registration | `{ first_name, last_name, email, password, ... }` | `{ user }` |
| `/api/auth/google/login` | POST | Google OAuth token exchange | `{ access_token, timezone }` | `{ token, user }` |
| `/api/auth/verify-email/{userId}` | POST | Email OTP verification | `{ email, otp: [] }` | Success confirmation |
| `auth/check-email` | POST | Check if email exists | `{ email }` | `{ exists: bool }` |
| `forgot-password` | POST | Initiate password reset | `{ email }` | Reset email sent |
| `reset-password` | POST | Complete password reset | `{ token, password }` | Success confirmation |

## Token Architecture

```mermaid
flowchart LR
    subgraph CLIENT["Client Side"]
        A[In-Memory Cache<br/>Fastest access]
        B[SecureStore<br/>Encrypted persistence]
    end

    subgraph SERVER["Server Side"]
        C[JWT Token<br/>Contains user_id, exp, iat]
        D[Token Validation<br/>Signature + Expiry check]
    end

    E[Login Success] -->|JWT issued| A
    E -->|JWT persisted| B
    A -->|Authorization header| C
    C --> D
    D -->|401 on expiry| A
    D -->|401 on expiry| B
```

## Auth State Machine

```mermaid
stateDiagram-v2
    [*] --> Loading: App starts
    Loading --> Unauthenticated: No token
    Loading --> Validating: Token found
    Validating --> Authenticated: Token valid
    Validating --> Unauthenticated: Token expired/invalid

    Unauthenticated --> Authenticated: Login/Register success
    Authenticated --> Unauthenticated: Logout
    Authenticated --> Unauthenticated: 401 on any API call

    Unauthenticated --> [*]: App closes
    Authenticated --> [*]: App closes (token persisted)
```

## Auth Service Layer

All authentication API calls are centralized in `authService`. This service handles:

1. **Request construction**: Building the correct endpoint URL and payload
2. **Error handling**: Categorizing errors (validation, authentication, server)
3. **Token synchronization**: Sending the token to the backend's session sync endpoint
4. **Input validation**: Basic validation before sending requests

```typescript
const authService = {
  login: (data: LoginData) => {
    // Validate inputs
    if (!data?.email || !data?.password) {
      return Promise.reject(new Error('Email and password are required'));
    }

    return apiClient
      .post(ROUTES.AUTH.LOGIN, data)
      .then(res => {
        if (!res.data) throw new Error('Empty response');
        return syncSessionToken(res.data);
      })
      .catch(handleAuthError);
  },

  register: (userData: RegisterData) => {
    if (!userData?.email || !userData?.password) {
      return Promise.reject(new Error('Missing required fields'));
    }
    return apiClient.post(ROUTES.AUTH.REGISTER, userData)
      .then(res => res.data)
      .catch(handleAuthError);
  },

  loginWithGoogle: (data: { access_token: string }) => {
    return apiClient
      .post(ROUTES.AUTH.GOOGLE, {
        access_token: data.access_token,
        timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
      })
      .then(res => syncSessionToken(res.data))
      .catch(handleAuthError);
  },
};
```

## Error Handling

The auth system categorizes errors and returns user-friendly messages:

```typescript
const handleAuthError = (err: AxiosError) => {
  const status = err.response?.status;

  if (status === 401) {
    // Invalid credentials
  } else if (status === 409) {
    // Email already exists
  } else if (status === 422) {
    // Validation error
  } else if (status === 500) {
    // Server error
  }

  return Promise.reject(err);
};

// Extract user-friendly error messages
const getErrorMessage = (err: any): string => {
  // Field-level errors
  if (err?.response?.data?.errors) {
    return Object.values(err.response.data.errors).flat()[0];
  }
  // General error message
  if (err?.response?.data?.message) {
    return err.response.data.message;
  }
  // Network error
  if (err?.message?.includes('Network')) {
    return 'Network error. Please check your connection.';
  }
  return 'An unexpected error occurred';
};
```

## Related Documents

- For email authentication: [Email/Phone Authentication](./02-email-phone-authentication.md)
- For Google authentication: [Google Authentication](./03-google-authentication.md)
- For session management: [Session Restore Flow](./04-session-restore-flow.md)
- For onboarding: [Registration and Onboarding Flow](./05-registration-onboarding-flow.md)
- For logout: [Logout and Cleanup](./06-logout-cleanup.md)
- For token storage: [Token Management](../04-api-services/02-token-management.md)
