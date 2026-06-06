# Email and Password Authentication

## Login Flow

Email/password login is the primary authentication method. The flow involves client-side validation, reCAPTCHA verification, API call, and state update.

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Hook
    participant reCAPTCHA
    participant API
    participant SecureStore

    User->>Screen: Enters email + password
    Screen->>Hook: updateField('email', value)
    Screen->>Hook: updateField('password', value)

    User->>Screen: Taps "Login"
    Screen->>Hook: handleLoginPress()

    Hook->>Hook: Validate form fields
    alt Validation fails
        Hook-->>Screen: Set field errors
        Screen->>User: Show validation errors
    else Validation passes
        Hook->>reCAPTCHA: Execute reCAPTCHA
        reCAPTCHA-->>Hook: reCAPTCHA token

        Hook->>API: POST /auth/login { email, password, token }
        API-->>Hook: { token, user }

        Hook->>SecureStore: Save token
        Hook->>Hook: Set auth state

        Hook-->>Screen: Set isLoggedIn = true
        Screen->>User: Show success animation

        Note over Screen,User: 1 second delay for branding
        Screen->>Screen: Navigate to Main app
    end
```

### Login Form Hook

```typescript
const useLoginForm = () => {
  const { setUser, setToken, refreshProfile } = useAuth();
  const captchaRef = useRef(null);
  const [formData, setFormData] = useState({ email: '', password: '' });
  const [fieldErrors, setFieldErrors] = useState({});
  const [generalError, setGeneralError] = useState('');

  const loginMutation = useLogin(
    (res) => {
      const apiRes = res.data || res;

      if (apiRes.status === false) {
        setGeneralError(apiRes.message || 'Authentication failed');
        return;
      }

      const token = apiRes.data?.token || apiRes.token;
      const userProfile = apiRes.data?.user || apiRes.data;

      if (token && userProfile) {
        setToken(token);
        setUser(userProfile);
        refreshProfile();
      }
    },
    (err) => {
      setFieldErrors(getFieldErrors(err));
      setGeneralError(getErrorMessage(err));
    }
  );

  const handleLoginPress = () => {
    // Client-side validation
    const errors = {};

    if (!formData.email) errors.email = 'Email is required';
    else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
      errors.email = 'Invalid email address';
    }

    if (!formData.password) errors.password = 'Password is required';

    if (Object.keys(errors).length > 0) {
      setFieldErrors(errors);
      setGeneralError(Object.values(errors)[0]);
      return;
    }

    // Execute reCAPTCHA before API call
    captchaRef.current?.execute();
  };

  return {
    formData, fieldErrors, generalError,
    updateField, handleLoginPress,
    loading: loginMutation.isPending,
  };
};
```

## Registration Flow

Registration collects user information, validates it, and creates an account on the server.

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Hook
    participant API
    participant NextScreen

    User->>Screen: Enters registration data
    Screen->>Hook: updateField(field, value)

    User->>Screen: Taps "Sign Up"
    Screen->>Hook: handleSignUpPress()

    Hook->>Hook: Validate all fields

    alt Validation fails
        Hook-->>Screen: Field errors
        Screen->>User: Show errors
    else Passes
        Hook->>API: POST /api/auth/register
        API-->>Hook: { user }

        Hook-->>Screen: Set isSuccess
        Screen->>User: Show success message

        Note over Screen,User: 2 second delay
        Screen->>NextScreen: Navigate to VerifyOTP
    end
```

### Registration Validations

| Field | Validation | Error Message |
|-------|-----------|---------------|
| first_name | Required, non-empty | "First name is required" |
| last_name | Required, non-empty | "Last name is required" |
| email | Required, valid format | "Invalid email address" |
| password | Required, min 8 chars | "Password must be at least 8 characters" |
| confirm_password | Required, must match | "Passwords do not match" |
| agree | Must be checked | "You must agree to the Terms & Privacy Policy" |

## OTP Verification

After registration, users verify their email via a One-Time Password sent to their registered email.

```mermaid
flowchart TD
    START[Registration Success] --> OTP[Verify OTP Screen]
    OTP --> INPUT[User enters 6-digit code]
    INPUT --> CHECK{All digits entered?}
    CHECK -->|No| INPUT
    CHECK -->|Yes| API[POST /api/auth/verify-email/{userId}]
    API --> VALID{Server response}

    VALID -->|Success| VERIFIED[Verified Screen]
    VALID -->|Error: Wrong code| RETRY[Show error, allow retry]
    RETRY --> INPUT

    VALID -->|Error: Expired| RESEND[Allow resend]
    RESEND --> API2[POST resend endpoint]
    API2 --> OTP

    VERIFIED --> NEXT[Navigate to Onboarding]
```

The OTP verification screen receives `userId` and `email` as navigation parameters. It auto-submits when all 6 digits are entered, providing a seamless verification experience.

## ReCAPTCHA Integration

The app uses reCAPTCHA v3 to prevent automated attacks on auth endpoints:

```typescript
// reCAPTCHA is executed before auth API calls
const handleLoginResult = (token: string) => {
  if (!token) {
    return setGeneralError('Security verification failed.');
  }

  loginMutation.mutate({
    email: formData.email,
    password: formData.password,
    timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
    'g-recaptcha-response': token,
  });
};
```

The reCAPTCHA token is obtained via a `ReCaptchaV3` component that wraps the Google reCAPTCHA service. The token is short-lived and must be obtained fresh for each auth attempt.

## Related Documents

- For Google authentication: [Google Authentication](./03-google-authentication.md)
- For auth flow overview: [Auth Flow Overview](./01-auth-flow-overview.md)
- For session management: [Session Restore Flow](./04-session-restore-flow.md)
- For OTP verification service: [Auth Services](../04-api-services/01-api-client-architecture.md)
