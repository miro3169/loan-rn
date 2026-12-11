# Loan applicant selfie, React Native version

Checks the applicant during an online loan form. I put this together in TypeScript for React Native.

The applicant records a short selfie. Scores go into the application record next to the document checks.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Quick start

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Things to know

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Not production code. Review the thresholds before you ship anything.
