Migration of the production DB is one of the operations we want to be extra careful with, as we want to minimise mistakes that could cost us downtime.

Suggested approach on how to prepare for migration of the production database:

1. Use the latest daily backup as a test environment. This is close to production, without actually being on production, and allows running the migrations.
  - It is not a 100% copy of production as the test environment will be using SQLite3 and not MySQL
2. Run a `autoreduce-webapp-manage shomigrations` to see a list of the migrations that will be applied.
3. Run the migration with `autoreduce-webapp-manage migrate` to apply the migrations.

