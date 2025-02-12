InBucket - internal mailing service for dev purposes.
By default, it was configured to a port that Windows occupies/block - The port was changed to be 5050

NPX Supabase start - create/launch a local Supabase instance

NestJS by default contains an analytics service that isn't supported by Windows - The service was disabled

Drizzle - a proxy service to simplify the with Supabase.

Supabase authenticaion module - Supabase offers many different services, and authentication is one of them which are leveraging. While the auth' service is designed by default to be client-facing (front-end), we have decided to use it with an ADMIN account for the backend instead.

