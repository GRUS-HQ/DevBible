# Firebase

Authentication, Firestore, Security Rules, FCM, and Admin SDK. Complements [SECURITY.md](../security/SECURITY.md), [ANDROID.md](../platforms/android/ANDROID.md), and [API_DESIGN.md](../web/API_DESIGN.md).

## Index

- [Authentication](#authentication)
- [Firestore](#firestore)
- [Security Rules](#security-rules)
- [Indexes](#indexes)
- [Admin SDK](#admin-sdk)
- [Cloud Messaging (FCM)](#cloud-messaging-fcm)
- [Emulator Suite](#emulator-suite)
- [Checklist](#checklist)

## Authentication

- The client authenticates with Firebase Auth; the **server validates the ID token** with `admin.auth().verifyIdToken(token)`.
- Never trust the `uid` sent by the client without validating the token.
- Use *custom claims* for roles (`role: "staff"`) and verify them on the server and in rules.
- Tokens are short-lived; the SDK renews them. Do not store ID tokens in logs.
- Login errors must be generic ("Invalid credentials") to avoid enumerating accounts.

## Firestore

- Model by queries: denormalize what is read together, but avoid duplication without a clear owner.
- Use `FieldValue.serverTimestamp()` for critical dates.
- Transactions/batches for atomic operations; never read-modify-write without a transaction.
- **Avoid `collection().get()` without pagination** on collections that grow; use `limit`, cursors, and indexes.
- Security rules **are not filters**: the query must be compatible with the rules.

## Security Rules

Principles: deny by default, validate authentication, ownership, and roles, and test with the emulator.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() {
      return request.auth != null;
    }
    function isOwner(uid) {
      return signedIn() && request.auth.uid == uid;
    }
    function isStaff() {
      return signedIn() && request.auth.token.role == 'staff';
    }

    match /users/{uid} {
      allow read, update: if isOwner(uid) || isStaff();
      allow create: if isOwner(uid);
      allow delete: if isStaff();
    }

    match /products/{productId} {
      allow read: if signedIn();
      allow write: if isStaff();
    }

    match /audit_logs/{logId} {
      allow read: if isStaff();
      allow write: if false; // Admin SDK only
    }
  }
}
```

- Do not use `allow read, write: if true` or broad wildcards (`match /{document=**}`) without specific rules.
- Validate fields in `request.resource.data` (types, sizes, allowed fields).
- Administrative writes must go through the Admin SDK (which ignores rules), not through the client.

## Indexes

- Composite indexes for queries with `where` + `orderBy` or multiple `where` clauses.
- Keep `firestore.indexes.json` in the repo and deploy with the CLI.
- Queries without an index fail in production even though they work in the emulator with a warning.

## Admin SDK

- Use **server only**. Never include a service account in the client.
- Configure via `FIREBASE_SERVICE_ACCOUNT` (JSON or base64) or a file path.
- Ignore `admin-sdk.json`/service account in Git and rotate keys periodically.
- Apply least privilege to the service account (do not use Owner).
- Fail fast if the credential is not configured; do not start in insecure mode.

## Cloud Messaging (FCM)

- Store tokens per user and remove invalid tokens after `UNREGISTERED` errors.
- Prefer topics for broadcasts and tokens for targeted messages.
- Send notifications via the Admin SDK on the server; never expose the server key to the client.
- Validate that the notification recipient matches the resource (avoid notifying another user).

## Emulator Suite

```bash
firebase emulators:start
```

- Develop and test rules locally with `@firebase/rules-unit-testing`.
- Test scenarios: no auth, owner, other user, staff, invalid fields.
- Use seed data and never point tests at the production project.

## Checklist

- [ ] ID tokens validated on the server
- [ ] Rules deny-by-default, with ownership and roles
- [ ] Rules tested in the emulator
- [ ] Composite indexes versioned
- [ ] Service account server-only and ignored in Git
- [ ] Paginated reads and queries compatible with the rules
- [ ] Invalid FCM tokens removed
