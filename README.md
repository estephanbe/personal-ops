# Personal Ops

A small personal task list: sign in with Google, then add, complete and delete tasks, each with a priority. Built with Next.js 16, TypeScript, Tailwind CSS, Supabase (sign-in and Postgres) and Prisma.

**Status: early prototype, not maintained.** Built in April and May 2026. The code as committed does not build without the changes below, and there are no tests.

## Security warning

The project pins Next.js 16.2.4, which has known critical vulnerabilities, including remote code execution in some configurations. Do not put it online before updating Next.js to a current release. See the [Next.js security advisories](https://github.com/vercel/next.js/security/advisories).

## Running it locally

You need Node.js, pnpm and a Supabase project with Google sign-in turned on.

1. Install, moving to a newer Next.js and to Prisma 6. Check first whether a newer security release of Next.js is out. The database settings in `prisma/schema.prisma` use a format that Prisma 7 no longer accepts.

   ```bash
   git clone https://github.com/estephanbe/personal-ops.git
   cd personal-ops
   pnpm add --ignore-scripts next@16.5.3 eslint-config-next@16.5.3 @prisma/client@6
   pnpm add --ignore-scripts -D prisma@6
   ```

2. Copy `.env.local.example` to `.env`, fill in your Supabase values, and add a `DIRECT_URL` line with the same value as `DATABASE_URL`. Prisma reads `.env`, not `.env.local`. Leave out `SUPABASE_SERVICE_ROLE_KEY`: the code does not use it. If your network has no IPv6, use Supabase's session pooler address for both database values.

3. Generate the Prisma client, create the table and start the app:

   ```bash
   pnpm prisma generate
   pnpm prisma db push
   pnpm dev
   ```

4. In the Supabase SQL editor, turn on row-level security for the table. Without it, depending on your project's settings, anyone with the public key could read or change every task.

   ```sql
   alter table "Task" enable row level security;
   ```

5. In Supabase, add `http://localhost:3000/auth/callback` to the allowed redirect URLs, then open <http://localhost:3000>.

With these versions `pnpm build` was checked on 1 January 2027 using Next.js 16.5.3 and Prisma 6.19.3. Running the app, signing in and the database steps were not re-tested.

## Known gaps

- After sign-in, the root page (`/`) is still the Next.js starter page. The task list is at `/dashboard`.
- The API accepts a description and a due date, but the form only offers a title and a priority.
- Most failures are silent: if loading, completing or deleting tasks fails, or sign-in fails, the page does not show an error.
- The `next` address in the sign-in callback is not checked.
- `pnpm lint` reports one error in `app/dashboard/page.tsx`.

## Main files

| Path | Contents |
|---|---|
| `app/login`, `app/auth/callback` | Google sign-in |
| `app/dashboard` | The task list |
| `app/api/tasks` | API to list, create, update and delete a user's own tasks |
| `middleware.ts` | Sends visitors who are not signed in to the login page |
| `prisma/schema.prisma` | The `Task` table |

## Author

Bisharah Estephan, [estephansoftware.com](https://estephansoftware.com)
