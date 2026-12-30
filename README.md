# Temple BEI Volunteer Hub

A web app where Brain Exercise Initiative volunteers at Temple University log hours, book shifts and read chapter news.

**Live site:** [temple-bei-v2.vercel.app](https://temple-bei-v2.vercel.app) · Built by Jace E. Roman, co-founder of the chapter

![Member management screen, shown with a local test account](local-preview.png)

## What it does
- **Members** log hours, book or drop shifts, set weekly availability and edit their profile.
- **E-board** members approve hours, create and assign shifts, publish the newsletter and see who has finished training.
- **Admins** manage accounts and roles, and can read a log of changes.
- **Everyone** can join a waitlist for a full shift, get shift reminders and view the student training slides.

## How it works
| Part | Built with |
|---|---|
| Interface | React 19, Vite |
| Live backend | Supabase: PostgreSQL functions called through [`src/supabase.js`](src/supabase.js), with SQL in [`supabase/migrations/`](supabase/migrations) |
| Sign-in | Supabase email and password, with emailed password reset |
| Hosting | Vercel, deployed from `main` |
| Local backend | Cloudflare Worker ([`worker/index.js`](worker/index.js)) with SQLite on D1 |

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

59 tests cover sign-in, roles, data isolation between members, shift capacity, booking conflicts, training records and hosting. Build first, because the hosting tests check the built files. SQL tests for the Supabase functions are in [`supabase/tests/`](supabase/tests).

## Design choices
- **Conflicts are checked on the server.** Shift capacity, double bookings and late drops are enforced by the server, not just the page.
- **Edited hours need approval again.** When a member changes or restores an entry, it goes back to pending. Officers' own entries are approved automatically and logged.
- **The directory hides private data.** Member lists leave out emails, availability and hour logs.

## Limits
- The Worker API trusts identity headers set by its original host. Don't deploy it by itself without real authentication in front of it.
- The newsletter publishes inside the app and doesn't send email. Shift reminders do.

More setup detail is in [START_HERE.md](START_HERE.md) and [docs/supabase-setup.md](docs/supabase-setup.md).

## License
The code is under the [MIT License](LICENSE). Brain Exercise Initiative and Temple University names, logos and training slides belong to their owners.
