# Media Handling

## The Challenge of Media in Mobile Apps

Media -- images and videos -- is the most resource-intensive part of any social application. Every media asset must go through a lifecycle that touches storage, bandwidth, rendering performance, and user experience.

The three fundamental challenges of media in mobile apps:

1. **Size vs. Quality**: High-resolution media looks great but consumes bandwidth and storage. Low-resolution media loads fast but looks poor.
2. **Network Variability**: Users switch between WiFi and cellular. Media that loads instantly on WiFi may take minutes on a weak cellular signal.
3. **Display Diversity**: The same image looks different on a small phone screen versus a tablet. Media must adapt to the display.

```mermaid
flowchart LR
    subgraph CAPTURE["Media Capture"]
        PICK[User picks from gallery]
        CAPTURE_CAM[Or takes a photo/video]
    end

    subgraph PROCESS["Processing Pipeline"]
        RESIZE[Resize for target use]
        COMPRESS[Compress for bandwidth]
        FORMAT[Choose optimal format]
    end

    subgraph DISPLAY["Display Pipeline"]
        THUMB[Thumbnail - instant load]
        PREVIEW[Preview - optimized resolution]
        FULL[Full resolution on demand]
    end

    subgraph INTERACTION["User Interaction"]
        SCROLL[View in feed]
        TAP[Tap for full-screen]
        ZOOM[Pinch to zoom]
    end

    CAPTURE --> PROCESS
    PROCESS --> DISPLAY
    DISPLAY --> INTERACTION
```

## The Media Display Strategy

Rather than loading the highest quality media immediately, the application uses a progressive display strategy that prioritizes perceived performance:

```mermaid
sequenceDiagram
    participant User
    participant Feed
    participant Cache
    participant Network

    User->>Feed: Scrolls to post with image

    Feed->>Cache: Check for cached thumbnail
    alt Cache hit
        Cache-->>Feed: Show thumbnail instantly
    else Cache miss
        Feed->>Network: Request optimized preview
        Network-->>Feed: Load preview (compressed)
        Feed->>Cache: Store for next time
    end

    Feed->>User: Post visible with preview image

    User->>Feed: Taps image for full-screen
    Feed->>Cache: Check for full resolution
    alt Cached
        Cache-->>Feed: Show full resolution instantly
    else Not cached
        Feed->>Network: Request full resolution
        Network-->>Feed: Load high quality
    end

    Feed->>User: Full-screen image viewer

    User->>Feed: Pinch to zoom
    Feed->>User: Native pinch-zoom gesture
```

## Images vs. Videos: Different Challenges

Images and videos have fundamentally different display requirements:

| Aspect | Images | Videos |
|--------|--------|--------|
| Loading | Single request, progressive JPEG/webp | Streaming, may need buffering |
| Display | Static, zoomable | Playback controls, seek |
| File size | 100KB - 5MB (compressed) | 1MB - 100MB+ |
| Thumbnail | Same image at lower resolution | Requires a separate thumbnail frame |
| User intent | Quick consumption | Longer attention, audio may be involved |

The application handles these differences with separate components:
- **expo-image** for efficient image loading with caching and placeholders
- **expo-video** for video playback with streaming support
- **Modal viewers** for full-screen experiences (ImageViewerModal, VideoPlayerModal)

## Why Chunked Upload Exists

The upload pipeline uses a resumable chunked strategy to handle large files reliably on mobile networks. The key insight is that mobile connections drop frequently. If a 50MB video fails at 95%, without chunking the user must re-upload the entire file. With 1MB chunks, only the last chunk needs to be retried.

This is not about speed -- it is about reliability on unreliable networks.

## Related Documents

- For the upload flow: [Post Creation](./02-post-creation.md)
- For media viewers: [Component Library](../../07-ui-design-system/02-component-library.md)
- For image display components: [UI Components](../../07-ui-design-system/02-component-library.md)
