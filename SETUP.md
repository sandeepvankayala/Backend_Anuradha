# Neon setup

1. Create a project at https://console.neon.tech (free tier is fine).
2. Click **Connect** and copy the connection string:
   postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require
3. Fill `.env` in this folder:
   PGHOST=HOST   PGDATABASE=DBNAME   PGUSER=USER   PGPASSWORD=PASSWORD
   (keep PGSSLMODE=require). Also set OWNER_PASSWORD.
4. Create tables - either:
   - Neon Console -> SQL Editor -> paste `schema.sql` -> Run, or
   - skip it; the app creates them on first start (DDL_AUTO=update).
5. Run: Eclipse -> Run As -> Spring Boot App (working dir = project root), or `mvn spring-boot:run`.

## Notes
- Neon sleeps when idle; the first request after a pause can take a few seconds.
- Use the direct host or the "-pooler" host; both work. The pool settings in
  application.properties are tuned for Neon.
- Deploying (Render/Railway/etc.): set the same variables from `.env` in the
  host's dashboard instead of uploading `.env`.
- Never commit `.env` (it is in .gitignore).
