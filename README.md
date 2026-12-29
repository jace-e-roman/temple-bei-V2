# Temple BEI Volunteer Hub

A web app where Brain Exercise Initiative volunteers at Temple University log hours, book shifts and read chapter news.

**Live site:** [temple-bei-v2.vercel.app](https://temple-bei-v2.vercel.app) · Built by Jace E. Roman, co-founder of the chapter

![Member management screen, shown with a local test account](local-preview.png)

## What it does
- **Members** log hours, book or drop shifts, set weekly availability and edit their profile.
- **E-board** members approve hours, create and assign shifts, and publish the newsletter.
- **Admins** manage accounts and roles.

## How it works
| Part | Built with |
|---|---|
| Interface | React 19, Vite |
| API | Cloudflare Worker ([`worker/index.js`](worker/index.js)) |
| Database | SQLite on Cloudflare D1, with Drizzle migrations ([`drizzle/`](drizzle)) |
| Sign-in on Vercel | Supabase email and password ([`src/supabase.js`](src/supabase.js)) |

**Which version is this?** `main` is the first version, built around the Worker API. The live site runs newer code. The move to a Supabase and PostgreSQL backend is in [pull request #1](https://github.com/z5rcnws7bz-eng/temple-bei-V2/pull/1).

## Run it locally
Needs Node.js 22.12 or later.

```bash
npm install
npm run db:local    # build, then create the local database
npm run dev:local   # start the app and API with a test admin account
```

Local data stays in `.wrangler/` and never touches the live site.

## Tests
```bash
npm run build
npm test
```

27 tests cover sign-in, roles, data isolation between members, shift capacity, booking conflicts and hosting. Build first, because the hosting tests check the built files.

## Design choices
- **Conflicts are checked on the server.** Shift capacity, double bookings and late drops are enforced by the API, not just the page.
- **Edited hours need approval again.** Changing or restoring an entry sends it back to pending.
- **The directory hides private data.** Member lists leave out emails, availability and hour logs.

## Limits
- The Worker API on `main` trusts identity headers set by its original host. Don't deploy it by itself without real authentication in front of it.
- The newsletter publishes inside the app and doesn't send email.

More setup detail is in [START_HERE.md](START_HERE.md).
