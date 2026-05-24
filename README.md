# Activity 13 — User Profile

> **🛠️ Stack for this lesson** — Expo SDK 54 / React Native 0.79 · runs in Expo Go on a real phone.
> 📥 Template: [/learn/m1/template/activity-13-user-profile](/learn/m1/template/activity-13-user-profile)

A small social app: sign in, view your profile, see suggested connections, follow / unfollow them. Auth state is shared via React Context and persisted to AsyncStorage so the user stays signed-in across app reload. The screens, the mock auth service, and the navigation are wired up — you'll fill in the form UI, the context functions that move data in and out, and the connections screen interactions.

**Time:** ~90 minutes · **Concept:** Concept 13 — Connected Apps and Context

---

## What You'll Build

| # | TODO | File |
|---|------|------|
| 1 | Wire `handleSignIn` — flip the loading flag, call `signIn`, navigate or alert | `screens/SignInScreen.js` |
| 2 | Build the AuthForm — email + password inputs and a submit button with loading state | `components/AuthForm.js` |
| 3 | Implement `signIn` in AuthContext — call AuthService, set state, persist | `contexts/AuthContext.js` |
| 4 | Implement `addNotification` and `clearNotification` in NotificationContext | `contexts/NotificationContext.js` |
| 5 | Toggle a user in/out of `followedUsers` and emit a notification | `screens/ConnectionsScreen.js` |
| 6 | Render the connections list with `FlatList` + `UserCard` | `screens/ConnectionsScreen.js` |
| 7 | Send notifications on follow / unfollow (built atop TODO #5) | `screens/ConnectionsScreen.js` |

Demo credentials are pre-configured: **email `demo@test.com`, password `password123`**.

## Run It

```bash
npm install --legacy-peer-deps
npx expo start
```

Scan the QR code with **Expo Go** on a phone that's on the same Wi-Fi as your computer, or press `w` to preview in a browser.

## Verify

Your activity is done when, on a real device:

- [ ] The Sign-In screen shows email + password inputs and a Sign In button.
- [ ] Submitting the demo credentials navigates to the Profile screen.
- [ ] Submitting wrong credentials shows an alert with the error from AuthService.
- [ ] Closing and re-opening the app keeps the user signed in (Profile loads directly).
- [ ] On Connections, the list renders 8 mock users via FlatList.
- [ ] Tapping Follow on a user toggles to Following and triggers a notification; tapping again unfollows.
- [ ] The notification badge in the header reflects the current notification count.

## Stretch

Pick one and write what you tried in your reflection:
- Persist `followedUsers` to AsyncStorage so the follow list survives reload.
- Add a Sign Out button on the Profile screen that clears storage and returns to Sign In.
- Add a search input on Connections that filters MOCK_USERS by name as the user types.

## 🪞 Reflect on Your Work

Answer in 2-3 sentences each, in this README under your TODO commits. Your tutor reads these as part of grading.

1. **What did you learn that you didn't know before?** Name the most surprising thing — a bug you hit, a syntax quirk, a way the simulator and real device differ.
2. **How did you collaborate with AI?** If you used Claude / ChatGPT / Cursor / Copilot, what part of the work did *you* contribute — the prompt, the verification, the design decision, the bug-fix? If you didn't use AI, what was the hardest thing to figure out alone?
3. **How do you know your code works?** Describe one specific thing you did to confirm — a test you ran, a screenshot you took, a behavior you watched on the device.

> AI is a great collaborator. Owning your thinking, verifying the output, and explaining your design choices is what *learning* looks like in this course.

## Submit

When the Verify checklist is green, head to **[/learn/m1/certification](/learn/m1/certification)** and submit your activity link. Include 1–2 screenshots of the running app on your device.

<!-- claude-template-fix: readme-v3 -->
