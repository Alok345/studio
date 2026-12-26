# Studio

A Next.js application with login, dashboard, project and enquiry pages. It uses Firebase for application data.

## Run locally

Install Node.js and npm, then run:

```sh
npm install
npm run dev
```

The application uses configuration in [`lib/firebase.ts`](lib/firebase.ts). Features that connect to external services require a working project and appropriate credentials.

The source references these client-side environment variables:

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_APP_ID`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`

Client-side environment variables are included in the browser bundle; do not put private service credentials in them.

The application code is in [`app/`](app/). Use `npm run build` to create a production build.
