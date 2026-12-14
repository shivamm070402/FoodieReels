# 6. Reels and Media Design

## Upload flow
1. Authenticated restaurant user requests an upload session.
2. API checks restaurant ownership, file type, size and quota.
3. API returns short-lived pre-signed upload URL.
4. Browser uploads directly to object storage.
5. Client calls completion endpoint.
6. Backend validates object metadata and queues processing.
7. Worker scans/validates media, transcodes variants and generates thumbnail.
8. Metadata status changes from `PROCESSING` to `PUBLISHED` after checks pass.
9. CDN serves processed media.

See `diagrams/05_reels_media_pipeline.mmd`.

## Storage
PostgreSQL stores metadata only:
- reel ID, restaurant ID, menu item ID
- caption, moderation state, publish timestamp
- object storage keys, duration, dimensions and processing status

Object storage holds original and transcoded files. CDN delivers public published assets.

## Feed API
Use cursor pagination rather than large offsets. Return a bounded page of metadata and playback URLs. Avoid loading all video bytes through the FastAPI application.

## Initial ranking
Start with deterministic relevance and freshness:
- user-selected category preferences
- serviceability / location
- published and moderated status
- freshness and aggregate engagement
- deduplicate restaurants/items where appropriate

Do not use raw engagement counts alone; normalize metrics and prevent obvious abuse. Treat any scoring weights as experiments, not universal truth.

## Safety and abuse controls
- Restrict upload types and sizes; inspect actual file content, not just extension.
- Generate random object keys.
- Keep storage buckets private by default; use controlled signed URLs where needed.
- Moderate content and provide report/takedown workflow.
- Rate-limit likes/views and avoid counting repeated refreshes as unique views.
- Apply retention rules to raw media and analytics events.
