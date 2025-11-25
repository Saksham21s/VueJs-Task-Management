# Problem: Image Caching and Memory Management

## The Problem

Social media feeds are image-heavy. A typical feed screen shows 10-20 post cards, each with at least one image. Scrolling through hundreds of posts means the application loads hundreds of images into memory. On devices with limited RAM (many Android devices have 2-3GB total RAM, of which the OS uses 1-1.5GB), this causes Out-of-Memory (OOM) crashes.

The naive approach — loading every image at full resolution and keeping it in memory — crashed the app consistently on mid-range Android devices after scrolling through 50-60 posts.

```
Memory Profile Before Optimization:
┌──────────────────────────────────────────┐
│  Device: Redmi Note 10 (4GB RAM)        │
│                                          │
│  After loading 20 feed items:            │
│  Image memory: 120MB (6MB per image)     │
│  Total app memory: 210MB                 │
│  OS memory pressure: Warning             │
│                                          │
│  After loading 50 feed items:            │
│  Image memory: 300MB                     │
│  Total app memory: 420MB                 │
│  OS kills app! (OOM)                     │
└──────────────────────────────────────────┘
```

## Why Images Consume So Much Memory

When `Image` (React Native) or `expo-image` loads a JPEG file, it does not display the JPEG directly. It decodes the JPEG into a raw bitmap in memory. A 3MB JPEG file (1920x1080 pixels) decodes to:

```
1920 × 1080 pixels × 4 bytes per pixel (RGBA) = 8.3MB in memory
```

That is 8.3MB of RAM for one image. Load 50 images, and that is 415MB just for images. Add the rest of the app (navigation, state, other screens), and OOM is inevitable.

## The Solution: Multi-Level Image Optimization

### Level 1: Downscale Images Before Display

The application never loads images at full resolution. An image displayed at 400x300 pixels only needs a 400x300 bitmap (480KB), not the full 1920x1080 (8.3MB).

`expo-image` handles this automatically with `contentFit: 'cover'` and proper sizing. The key is to always specify image dimensions:

```typescript
// ❌ BAD: No dimensions — loads full resolution
<Image source={{ uri: post.image }} style={{ flex: 1 }} />

// ✅ GOOD: Known dimensions — loads only what is needed
<Image
  source={{ uri: post.image }}
  style={{ width: '100%', height: 300 }}
  contentFit="cover" // expo-image scales efficiently
/>
```

### Level 2: Image Cache with LRU Eviction

The application uses `expo-image`'s built-in disk cache, which stores decoded images on disk (not in memory). When an image is requested, `expo-image` checks:

1. **Memory cache**: Is the decoded image in RAM? (fastest)
2. **Disk cache**: Is the encoded image on disk? (fast)
3. **Network**: Download the image (slow)

The disk cache uses LRU (Least Recently Used) eviction — when the cache reaches its size limit, the least recently accessed images are deleted.

```mermaid
flowchart TD
    REQUEST[Image requested] --> MEM_CACHE{In memory cache?}
    MEM_CACHE -->|Yes| DISPLAY[Display from memory - 0ms]
    MEM_CACHE -->|No| DISK_CACHE{In disk cache?}
    DISK_CACHE -->|Yes| LOAD_DISK[Load from disk]
    LOAD_DISK --> DECODE[Decode at display size]
    DECODE --> CACHE_MEM[Store in memory cache]
    CACHE_MEM --> DISPLAY

    DISK_CACHE -->|No| NETWORK[Download from network]
    NETWORK --> SAVE_DISK[Save to disk cache]
    SAVE_DISK --> DECODE

    DISK_CACHE -->|Cache full| EVICT[LRU Eviction<br/>Remove oldest images]
    EVICT --> NETWORK
```

### Level 3: Progressive Loading with Thumbnails

Instead of loading the full image immediately, the application shows a low-resolution thumbnail first, then replaces it with the full image:

```typescript
<Image
  source={{ uri: post.image }} // Full resolution (will be downscaled)
  placeholder={{ uri: post.thumbnail }} // 50x50 thumbnail (blurred)
  contentFit="cover"
  transition={300} // 300ms fade transition
/>
```

The thumbnail is a separate image (50x50 pixels, ~2KB) that loads instantly. The full image loads in the background. When it arrives, it fades in over 300ms. The user sees content immediately, and the gradual sharpening feels polished rather than slow.

### Level 4: Memory Budget Monitoring

For the FlashList feed, the application monitors the total image memory and clears the cache when the budget is exceeded:

```
Memory Budget:
├── Images: 100MB max (decoded bitmaps)
├── State: 50MB (navigation, Redux/Zustand, TanStack Query)
├── Other: 50MB (RN runtime, Hermes, native modules)
└── Buffer: 100MB (OS reserves, other apps)
           ─────
    Total: 300MB (safe limit for 4GB devices)
```

When the image memory exceeds 100MB, `expo-image`'s cache is cleared and images are reloaded from disk (still fast, but not instant).

## Results After Optimization

```
Device: Redmi Note 10 (4GB RAM) — Before → After
┌──────────────────────────────────────────┐
│  Image memory (20 items): 120MB → 25MB   │
│  Image memory (100 items): OOM → 60MB    │
│  Image quality: Full → Perceptually same │
│  Cold start load time: 5s → 2.5s         │
│  OOM crashes: Frequent → None            │
└──────────────────────────────────────────┘
```

## Key Lessons

1. **Always specify image dimensions**. A flex:1 with no dimensions loads the full resolution bitmap.
2. **Use thumbnails + progressive loading**. The user should see something immediately, not a blank space.
3. **Set a memory budget**. Without a budget, images will consume all available RAM.
4. **`expo-image` is significantly better than React Native `Image`**. It handles caching, downscaling, and memory management automatically.
5. **Test on a 2GB RAM device**. If the app works on a 2GB device, it works everywhere.

## Related

- [Media Handling](../06-features/02-posts/05-media-handling.md)
- [FlashList Optimization](../09-performance/02-flash-list-optimization.md)
- [Caching Strategy](../09-performance/01-caching-strategy.md)
