# LLAW2001 Required Cases

Version 3.9 of a mobile-friendly study app for the LLAW2001 required cases. The app is a static, single-page HTML site and is published with GitHub Pages:

**Live site:** https://plethora2007.github.io/LLAW2001/

## Features

- Sign up, sign in, and recover a password with Supabase Auth.
- Sign in with LinkedIn through Supabase OAuth.
- Sign in with Google through Supabase OAuth.
- Sign in with a passkey after registering one while signed in.
- Maintain a private case bank with search, sorting, labels, and review ratings.
- Preserve paragraph breaks in case holding summaries in the case bank and flashcards.
- Study with random flashcards in Case → Holding or reverse Name the Case mode, with active-recall reveal, tag filters, and rating filters.
- Import and export case data as JSON.
- Share messages with other signed-in users on the message board.
- Read the app's Terms and Conditions and Disclaimer from the footer.
- Responsive layouts for phones and desktop screens.
- Follow the device's light or dark appearance by default, with a persistent manual theme toggle.

## Run and deploy

There is no build step or package installation. The app is served from `index.html` and loads Tailwind CSS, Lucide icons, and Supabase JS from CDNs, so a network connection is required.

To publish with GitHub Pages:

1. Put `index.html` at the root of the repository.
2. In GitHub, open **Settings → Pages** and select the branch and `/ (root)` as the publishing source.
3. Configure the Supabase project as described below.

## Supabase configuration

The app uses Supabase for authentication, per-user case data, and the shared message board. In `index.html`, configure these constants for your Supabase project:

- `SUPABASE_URL`
- `SUPABASE_ANON_KEY` (use the project's publishable/anon key; never put a `service_role` key in this client-side app)
- `PASSWORD_RESET_REDIRECT_URL` (the deployed app URL)

Enable the Email provider in Supabase Auth. Under **Authentication → URL Configuration**, set the Site URL to the deployed URL and add it to Redirect URLs. For this deployment, use:

```text
https://plethora2007.github.io/LLAW2001/
```

Passkey sign-in uses Supabase's experimental WebAuthn support and requires `@supabase/supabase-js` v2.105.0 or later. In **Authentication → Passkeys**, enable passkey authentication and configure:

- **Relying Party Display Name:** `LLAW2001 Required Cases`
- **Relying Party ID:** `plethora2007.github.io`
- **Relying Party Origins:** `https://plethora2007.github.io`

Users can register a passkey from **Account Security** after signing in. They can then choose **Sign in with a passkey** on the login screen. Open the app directly at its GitHub Pages URL for passkey ceremonies; avoid using a Google Sites embed.

### LinkedIn sign-in

LinkedIn sign-in uses the Supabase **LinkedIn (OIDC)** provider:

1. Create or open a LinkedIn app in the LinkedIn Developer Portal and enable Sign In with LinkedIn using OpenID Connect.
2. In Supabase, open **Authentication → Providers → LinkedIn (OIDC)**, enable it, and enter the LinkedIn Client ID and Client Secret.
3. Copy the Supabase callback URL shown in the provider settings:

   ```text
   https://sgrgzhzlblevralnlkut.supabase.co/auth/v1/callback
   ```

4. Add that callback URL to the LinkedIn app's authorized redirect URLs.
5. Under **Authentication → URL Configuration**, keep the deployed app URL in Supabase's Redirect URLs:

   ```text
   https://plethora2007.github.io/LLAW2001/
   ```

### Google sign-in

Google sign-in uses Supabase OAuth:

1. Create an OAuth client ID in the Google Cloud Console and configure the OAuth consent screen.
2. In Supabase, open **Authentication → Providers → Google**, enable it, and enter the Google Client ID and Client Secret.
3. Copy the Supabase callback URL shown in the provider settings and add it to the Google OAuth client's authorized redirect URIs:

   ```text
   https://sgrgzhzlblevralnlkut.supabase.co/auth/v1/callback
   ```

4. Ensure the deployed app URL is listed in Supabase **Authentication → URL Configuration → Redirect URLs**:

   ```text
   https://plethora2007.github.io/LLAW2001/
   ```

For local development, serve the files from an HTTP server rather than opening `index.html` as a `file://` URL. Add the local URL to Supabase Redirect URLs and temporarily set `PASSWORD_RESET_REDIRECT_URL` to that URL if testing password recovery locally.

## Database setup

Run the following SQL in **Supabase → SQL Editor** for a new project. It creates the user-owned case table and the shared message board, with row-level security enabled.

```sql
create table if not exists public.cases (
    id text primary key,
    user_id uuid not null references auth.users(id) on delete cascade,
    name text not null,
    citation text,
    year integer,
    labels text[] not null default '{}',
    ratio text,
    review_status text check (review_status is null or review_status in ('again', 'good')),
    is_sample boolean not null default false,
    created_at timestamptz not null default now(),
    updated_at timestamptz not null default now()
);

create index if not exists cases_user_created_at_idx
    on public.cases (user_id, created_at desc);

alter table public.cases enable row level security;
grant select, insert, update, delete on public.cases to authenticated;

drop policy if exists cases_select_own on public.cases;
create policy cases_select_own on public.cases
    for select to authenticated using (auth.uid() = user_id);

drop policy if exists cases_insert_own on public.cases;
create policy cases_insert_own on public.cases
    for insert to authenticated with check (auth.uid() = user_id);

drop policy if exists cases_update_own on public.cases;
create policy cases_update_own on public.cases
    for update to authenticated
    using (auth.uid() = user_id)
    with check (auth.uid() = user_id);

drop policy if exists cases_delete_own on public.cases;
create policy cases_delete_own on public.cases
    for delete to authenticated using (auth.uid() = user_id);

create table if not exists public.messages (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null references auth.users(id) on delete cascade,
    content text not null check (char_length(btrim(content)) between 1 and 1000),
    created_at timestamptz not null default now()
);

create index if not exists messages_created_at_idx
    on public.messages (created_at desc);

alter table public.messages enable row level security;
grant select, insert on public.messages to authenticated;

drop policy if exists messages_select_authenticated on public.messages;
create policy messages_select_authenticated on public.messages
    for select to authenticated using (true);

drop policy if exists messages_insert_own on public.messages;
create policy messages_insert_own on public.messages
    for insert to authenticated with check (auth.uid() = user_id);

create table if not exists public.message_likes (
    message_id uuid not null references public.messages(id) on delete cascade,
    user_id uuid not null references auth.users(id) on delete cascade,
    created_at timestamptz not null default now(),
    primary key (message_id, user_id)
);

create index if not exists message_likes_message_id_idx
    on public.message_likes (message_id);

alter table public.message_likes enable row level security;
grant select, insert, delete on public.message_likes to authenticated;

drop policy if exists message_likes_select_authenticated on public.message_likes;
create policy message_likes_select_authenticated on public.message_likes
    for select to authenticated using (true);

drop policy if exists message_likes_insert_own on public.message_likes;
create policy message_likes_insert_own on public.message_likes
    for insert to authenticated with check (auth.uid() = user_id);

drop policy if exists message_likes_delete_own on public.message_likes;
create policy message_likes_delete_own on public.message_likes
    for delete to authenticated using (auth.uid() = user_id);
```

The message board shows the 50 newest messages. Signed-in users can read all posts, insert messages as themselves, and like or unlike messages once each. The browser client does not expose edit or delete actions for posts.
