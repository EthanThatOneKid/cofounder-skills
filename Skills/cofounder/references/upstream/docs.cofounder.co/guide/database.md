# Database

Source: https://docs.cofounder.co/guide/database
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Query your app's database, change rows and schema, ship functions, try changes on a branch, set up social sign-in, move files in and out of storage, and connect servers hosted elsewhere.

Use your Cofounder login to query your managed Supabase database, change
its schema, deploy functions, and manage files. You only need to handle a
database key when connecting a server hosted elsewhere.

Production is the default. Use `database_refs_list` to find the right
database, then pass `resource` and, on tools that accept it, `branch`.
