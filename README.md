# Bidder verification on React Native

Checks registered bidders before they can place a bid. Written in TypeScript, targeting React Native.

Each bidder verifies once at registration; the paddle only goes live after a pass.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Full pipeline

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Only tested on the hardware I had around, so your mileage may vary.
