# PostgreSQL setup

1. Replace in your backend project: `pom.xml`, `src/main/resources/application.properties`.
   Put `.env` (and `.gitignore`) in the backend project root (next to pom.xml).
2. Create the DB and tables:
   createdb shop_catalogue
   psql -d shop_catalogue -f schema.sql
   (or skip schema.sql and let Hibernate create them with DDL_AUTO=update)
3. Edit `.env`: set PGPASSWORD and OWNER_PASSWORD.
4. Run: Eclipse -> Run As -> Spring Boot App (working dir = project root), or `mvn spring-boot:run`.

## Railway
Add a PostgreSQL service, then in your backend service Variables reference it:
PGHOST, PGPORT, PGDATABASE, PGUSER, PGPASSWORD (Railway provides these),
plus PGSSLMODE=require if using the public proxy, JWT_SECRET, OWNER_*, WHATSAPP_NUMBER.
Old MySQL data is not moved by this; re-add agencies/products, or export and import them.
