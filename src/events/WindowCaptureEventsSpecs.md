# WindowCaptureEvents — Specs

## Summary

One-shot window screenshots for thumbnails and Preview. macOS 26+ initially captures through
ScreenCaptureKit (`WindowCaptureScreenshots`). Older systems, and systems where a ScreenCaptureKit
request times out, use the existing `CGSHWCaptureWindowList` backend instead. Both backends provide
thumbnail images and full-resolution selected-window previews.

## Admission and fallback

- At most two ScreenCaptureKit screenshot requests may be outstanding. A slot remains occupied until
  Apple's asynchronous completion handler arrives.
- Requests are deduplicated per window and resolution. Selected Preview frames outrank visible
  thumbnails, which outrank background work.
- A request that fails to complete within 2.5 seconds permanently disables ScreenCaptureKit for that
  process, saves the SkyLight backend preference, and reroutes outstanding work to serial private capture.
- Closing the switcher or terminating the application drops queued requests before they reach macOS.
- With background capture disabled, focus changes do not initiate screenshots and a switcher activation
  captures only its visible viewport.
- If Screen Recording permission is already granted, permission detection uses the non-recording
  preflight API and never starts a ScreenCaptureKit session.

## SCK API selection (macOS 26+)

Two public one-shot APIs exist, each broken differently:

- `captureSampleBuffer` returns a zero-copy IOSurface, but Apple implements each call by creating and
  destroying a capture stream. On some machines that churn leaks WindowServer memory until macOS
  force-logs-out the session (#5786). Each call also emits WindowServer `Creating sharing context` events
  and `Screenshots via streams are inefficient` warnings.
- `captureScreenshot` (new in macOS 26) creates no per-call stream (zero of the above events), but:
  - it fails with `SCStreamError -3811` for a fullscreen window whose Space is not frontmost (it succeeds
    when that Space is frontmost, and for minimized, other-Space, partially-offscreen, and tabbed windows);
  - it returns a copied `CGImage` instead of an IOSurface, which measurably slows full-resolution captures
    of large windows (relevant to Preview; at thumbnail sizes it is slightly *faster* than
    `captureSampleBuffer`).

Routing: `captureScreenshot` for every non-fullscreen window, including full-resolution Preview frames;
fullscreen windows use `captureSampleBuffer`.

## Edge cases

- **Stale fullscreen state**: `isFullscreen` is snapshotted on the main thread when the burst is built, so
  a window mid-transition can be routed to `captureScreenshot` and fail with -3811. Deliberately no
  fallback/retry: the thumbnail keeps its previous contents and the next refresh re-routes. A fallback
  would silently reintroduce stream churn and hide new failure modes.
- **Preview remains session-scoped**: only the selected window and its cycling neighbors receive
  full-resolution captures. Private-backend thumbnails are downscaled before being retained.
- **Privacy attribution cost is API-independent**: both APIs flip replayd's screen-capture attribution
  (~4 `updateScreenCaptureDidStart` events per capture) and cost systemstatusd the same CPU (measured
  within 2%). Switching APIs fixes the WindowServer leak, not the per-capture attribution overhead.

## Measurements (2026-07-11, macOS 26.5.1, M-series, 29-window payload, 10 switcher cycles per run)

| per run (~355 captures) | captureSampleBuffer | captureScreenshot |
|---|---|---|
| WindowServer sharing contexts / warnings | ~355 / ~355 | 0 / 0 |
| capture latency mean (thumbnail sizes) | 706 ms | 644 ms |
| capture latency mean (full-res, ≤5.2 MP) | 709 ms | 664 ms |
| replayd CPU | 2.0 s | 1.8 s |
| systemstatusd CPU | 4.8 s | 4.7 s |
| failures | 0 | only fullscreen-on-inactive-Space, always -3811 |
