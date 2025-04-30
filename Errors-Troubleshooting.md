### Error message - Invalid JWT: unable to parse or verify signature. token signature is invalid...
Run the command:
```
npx supabase status
```
and re-assign the keys to your _.env_ file as they may be incorrect.

### Error message - Database connection failed
First, make sure you know how to connect to the database locally with a database client as specified for your instance in the DB Url when running the following command -
```
npx supabase status
```

If for some reason your local database instance is no longer able to connect, use the following commands to reinitialize it -
```
npx supabase stop
npx supabase start
```
This will restart the Docker container of Supabase and will download 
and reinstall any broken components of the instance.

After restarting your instance, try once again to reconnect to your database

### Error message - Failing to recreate Drizzle migration files
It's most likely that you have conflicts. The following command should resolve it all, but it will reset the content of the database -

```
npx supabase db reset
```

After resetting the database, all data will be removed and you will need to recreate the tables by running the migration again. Best to run the generate command as well to make sure all the latest schema changes are present -

```
npx drizzle-kit generate
npx drizzle-kit migrate
```
