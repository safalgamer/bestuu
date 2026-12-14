# BESTUU

A private digital friendship companion for exactly two people.

- Two-person private space (invite code, 2-member cap enforced by Firestore rules)
- Chat: text + voice notes
- Memories, Calendar pins, Daily question, mood check-ins
- Study Pomodoro timer, tic-tac-toe, 5 themes
- Local-first: every action saves to the phone first, then syncs

## Install (Android)

Grab the latest APK from the **Releases** tab on this page, open it on your
phone, and allow "install unknown apps" for your browser when Android asks.

Onboarding → join with the invite code shown in the other person's app.

## Stack

Kotlin · Jetpack Compose · Material 3 · Room · Hilt · WorkManager ·
DataStore · Firebase (anonymous Auth + Firestore only).

## Notes

- Debug-signed APK — fine for two friends, not for public distribution.
- No Firebase Storage (budget is Rs. 0): voice notes travel as small base64
  chunk documents inside Firestore.
- Firebase project: `testing-a0961` (Spark free tier).
