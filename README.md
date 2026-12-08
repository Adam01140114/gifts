# Gifts

A Christmas gift tracker: one gift tag per friend, each gift marked Idea, Bought, Wrapped or Given, with a countdown to Christmas and spending against a budget. Data is saved per user in Firebase (Auth + Firestore).

## Run

Serve the folder and open it at `http://localhost:<port>` (Firebase sign-in allows `localhost` by default, not `127.0.0.1`), for example:

```
npx serve .
```

## Firebase setup

1. Add the rules in `firestore-rules-addition.txt` to your Firestore security rules and publish them.
2. Turn on Google and/or Email/Password under Authentication → Sign-in method.
3. If you host it somewhere other than localhost, add that domain under Authentication → Settings → Authorized domains.
