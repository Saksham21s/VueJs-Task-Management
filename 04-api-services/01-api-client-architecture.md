# API Client Architecture

## Axios-Based HTTP Client

The application uses Axios as its HTTP client. Axios provides three features that are essential for this application:

1. **Request interceptors**: Inject authentication tokens into every request
2. **Response interceptors**: Handle 401 responses globally
3. **Upload progress tracking**: Monitor media upload progress

## Dual Client Pattern

The application uses two Axios instances: one for the main API and one for admin endpoints.

```typescript
const BASE_URL = process.env.EXPO_PUBLIC_API_URL;
const ADMIN_URL = process.env.EXPO_PUBLIC_ADMIN_API_URL;

export const apiClient = axios.create({
  baseURL: BASE_URL,
  timeout: 60000,
  headers: {
    'Content-Type': 'application/json',
    Accept: 'application/json',
  },
});

export const adminClient = axios.create({
  baseURL: ADMIN_URL,
  timeout: 60000,
  headers: {
    Accept: 'application/json',
  },
});
```

**Why two clients?** Admin endpoints use a different base URL and may have different authentication requirements. Using separate clients avoids conditionals in every API call.

## Request Interceptor: Token Injection

The request interceptor automatically injects the Bearer token into every request. It uses a three-tier lookup strategy for optimal performance.

```mermaid
flowchart TD
    REQUEST[Outgoing Request] --> CHECK_CACHE{Token cached in memory?}
    CHECK_CACHE -->|Yes| INJECT[Inject into Authorization header]
    CHECK_CACHE -->|No| READ_SS[Read from SecureStore]
    READ_SS --> FOUND{Token found?}
    FOUND -->|Yes| CACHE_IT[Cache in memory + inject]
    FOUND -->|No| SEND[Send request without auth]
```

```typescript
const injectTokenInterceptor = (client: AxiosInstance) => {
  client.interceptors.request.use(
    async (config) => {
      const injectToken = (token: string | null) => {
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      };

      // Tier 1: Check in-memory cache (fastest)
      if (cachedToken) return injectToken(cachedToken);

      // Tier 2: Read from SecureStore (slower, encrypted)
      try {
        const token = await SecureStore.getItemAsync('auth_token');
        if (token) {
          cachedToken = token; // Warm the cache
        }
        return injectToken(token);
      } catch {
        return config;
      }
    },
    (error) => Promise.reject(error)
  );
};
```

### Why In-Memory Cache?

Reading from SecureStore is an async operation that takes 1-5ms. While this sounds fast, it adds overhead to every API request. The in-memory cache avoids this overhead entirely after the first request.

## Response Interceptor: 401 Handling

The response interceptor handles authentication errors globally:

```typescript
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Clear in-memory cache immediately
      // Prevents any further requests from using the invalid token
      cachedToken = null;
    }
    return Promise.reject(error);
  }
);
```

When the server returns 401:
1. The in-memory token cache is cleared immediately
2. No further requests will use the old token
3. The auth store's `refreshProfile` function detects the 401 and triggers logout

This pattern ensures that even if multiple requests are in-flight when the token expires, subsequent requests will not carry the invalid token.

## Timeout Configuration

Different types of requests have different timeout requirements:

| Request Type | Timeout | Rationale |
|-------------|---------|-----------|
| General API | 60 seconds | Covers slow connections for most operations |
| Feed queries | 15 seconds | Feed data should load quickly; fail fast |
| Media upload | No timeout (axios default) | Large files take time; progress tracking handles UX |
| Auth requests | 30 seconds | Login/register should complete within reasonable time |

Feed queries use a shorter timeout to prevent the feed from hanging on slow connections:

```typescript
const getPosts = (tab: string, page: number, signal?: AbortSignal) => {
  return apiClient.get(endpoint, {
    params: { page },
    signal,
    timeout: 15000,  // 15 seconds for feed
  });
};
```

## Upload Progress Tracking

Axios provides native upload progress events through the `onUploadProgress` callback. The app uses this for chunked uploads:

```typescript
const uploadPostImage = (
  formData: FormData,
  onUploadProgress?: (progress: number) => void,
  params: Record<string, any>
) => {
  return apiClient.post(endpoint, formData, {
    params,
    headers: { 'Content-Type': 'multipart/form-data' },
    onUploadProgress: (progressEvent) => {
      const total = progressEvent.total || progressEvent.loaded;
      const percent = total > 0
        ? Math.round((progressEvent.loaded * 100) / total)
        : 0;
      onUploadProgress?.(percent);
    },
  });
};
```

## Error Normalization

The service layer normalizes API responses to handle the varying response structures from different endpoints:

```typescript
// Some endpoints return { data: [...] }
// Some return { posts: [...] }
// Some return { data: { posts: [...] } }

const normalizePostResponse = (data: any) => {
  const postsData = data?.posts
    || data?.data?.posts
    || data?.results
    || data?.data?.data
    || data?.data
    || data;

  const validPosts = Array.isArray(postsData)
    ? postsData
    : Array.isArray(data?.results) ? data.results
    : Array.isArray(data?.data) ? data.data
    : [];

  return {
    posts: validPosts,
    current_page: data?.current_page ?? 1,
    next_page: data?.next_page ?? null,
    last_page: data?.last_page ?? 1,
  };
};
```

This normalization happens at the service layer, so hooks and screens always receive a consistent data structure regardless of which endpoint they call.

## Sync Post for Token Synchronization

A specialized `syncPost` function handles token synchronization with form-encoded data:

```typescript
export const syncPost = (endpoint: string, payload: string) => {
  return axios.post(`${BASE_URL}/${endpoint}`, payload, {
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
      'Accept': 'application/json',
    },
  });
};
```

This is used specifically for the `saveToken` endpoint that synchronizes the authentication session between the mobile app and the backend. The form-encoded content type is required by this specific endpoint.

## Request Pipeline

```mermaid
flowchart TD
    A[Hook/Calls Service Method] --> B[Service calls apiClient.get/post/put/delete]
    B --> C[Request Interceptor]
    C --> D{Token in cache?}
    D -->|Yes| E[Inject Bearer token]
    D -->|No| F[Read from SecureStore]
    F -->|Found| G[Cache + Inject]
    F -->|Not Found| H[Send without auth]
    E --> I[Send Request]
    G --> I
    H --> I
    I --> J[Server processes request]
    J --> K[Response Interceptor]
    K --> L{Status 401?}
    L -->|Yes| M[Clear token cache]
    L -->|No| N[Return response]
    M --> O[Reject with error]
    N --> P[Return normalized data to service]
    P --> Q[Service returns to hook]
```

## Related Documents

- For token management: [Token Management](./02-token-management.md)
- For storage services: [Storage Strategy](./03-storage-strategy.md)
- For API routes: [API Route Design](../12-backend/01-api-design.md)
- For media upload: [Media Handling](../06-features/02-posts/05-media-handling.md)
