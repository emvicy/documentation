# Database schema changes and migrations

The root `README.md` lists migrations as a built-in feature. In this repository,
the observable schema-change mechanism is part of `MVC\DB\Model\Db` and the
ORM table classes. It is not a separate timestamped migration-file runner.

Table classes declare fields and related metadata. `Db` creates a table when it
does not exist. Its `synchronizeFields()` method compares the declared fields
with the current table and issues `ALTER TABLE` statements to add, change or
drop columns. The model destructor calls this synchronization and regenerates
the corresponding table DataType class.

## Operational care

Schema synchronization can change or drop database columns based on the table
class definition. Review the table class and database state, take a backup, and
test changes against a non-production database before running code that
initializes the affected table. Do not treat this mechanism as a versioned,
reviewable migration history: no such migration-file workflow is present in the
repository paths inspected for this guide.

For database connection setup and ORM operations, see [database](database.md).
