# Supabase setup

The shared food catalog is stored in Supabase. Daily meal logs, goals, and favorites remain local to each user's device.

## Configure the database

1. Open the Supabase project's **SQL Editor**.
2. Run all of [`supabase-setup.sql`](./supabase-setup.sql). It creates the shared catalog, public read access, writer authorization, and seeds the existing 114 foods in their original order.
3. In **Authentication → Users**, create the admin account using the email configured in `supabase-setup.sql` (`yazancot@protonmail.com`). Set its password there, and disable public sign-ups in the Auth settings.
4. Deploy the app over HTTPS. The browser configuration in `supabase-config.js` uses the project's public publishable key; never put a `service_role` or secret key in the app.

All visitors can read the shared catalog. Only authenticated emails listed in `catalog_writers` can add foods. Database row-level security enforces this even if someone bypasses the app UI.

## Add the predefined editor later

Create or invite the user's account in **Authentication → Users**, then run this in the SQL Editor, replacing the example with their email:

```sql
insert into public.catalog_writers (email, role)
values (lower(trim('editor@example.com')), 'editor')
on conflict (email) do update set role = excluded.role;
```

The editor signs in under **Settings → Manage foods** and can add catalog entries. New entries are shared with everyone after they refresh the app.

## Preserve existing logs

Existing meal logs and backups refer to foods by position. The app converts saved logs to stable Supabase food IDs when it loads the catalog; the migration therefore keeps the original category order. Existing daily logs stay on each device and are not uploaded to Supabase. Do not reorder or delete catalog entries.
