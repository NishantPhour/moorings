# Migration steps

Move the Mooring Booking tables from the Ledger database to their own database.

- Run one command at a time. If there is an error that is not listed here, stop.
- SQL steps: run in `psql`, connected to the new database.
- `manage_mo.py` steps: run in the new Mooring Booking container.
- Replace the names in `<>`.

## Step 1: Create new database
```
CREATE DATABASE <new_db>;
CREATE USER <new_user> WITH PASSWORD '<password>';
GRANT ALL PRIVILEGES ON DATABASE <new_db> TO <new_user>;
\c <new_db>
CREATE EXTENSION postgis;
GRANT ALL ON SCHEMA public TO <new_user>;
```

## Step 2: Dump from ledger_prod
In the ledger daily container:
```
pg_dump -h <host> -U <ledger_user> -W --no-owner --no-privileges -t 'mooring_*' -t 'django_*' -t 'taggit_*' -t 'auth_group' -t 'auth_group_permissions' -t 'auth_permission' --exclude-table-data=django_session --exclude-table-data=django_cron_cronjoblog ledger_prod > mooring_prod_YYYY_MM_DD.sql
```
The file has customer data. Do not copy it to a PC.

## Step 3: Import database
In the same folder:
```
psql -h <host> -U <new_user> -W <new_db> < mooring_prod_YYYY_MM_DD.sql > import.log
```
Only these errors are expected, because these tables stay in the Ledger database:
```
ERROR:  relation "public.accounts_emailuser" does not exist
ERROR:  relation "public.payments_invoice" does not exist
```
Compare the number of bookings. Run this in both databases; the numbers must be the same:
```
select count(*) from mooring_booking;
```

## Step 4: Copy the migration history
In `psql` on the new database:
```
CREATE TABLE django_migrations_temp AS SELECT * FROM django_migrations;
```

## Step 5: Delete migrations
```
DELETE FROM django_migrations WHERE id > 11;
SELECT id, app, name FROM django_migrations ORDER BY id;
```
11 rows must be left: only `contenttypes`, `auth`, `accounts` and `address`.

## Step 6: Run migrations for ledger_api_client
In the new pod, check the database name first. It must be the new database:
```
python manage_mo.py shell -c "from django.conf import settings; print(settings.DATABASES['default']['NAME'])"
```
Then:
```
python manage_mo.py migrate ledger_api_client
```

## Step 7: Put back the migrations deleted in Step 5
```
INSERT INTO django_migrations (id, app, name, applied) SELECT id, app, name, applied FROM django_migrations_temp WHERE id > 11;
```

## Step 8: Delete the django_cron migrations
```
DELETE FROM django_migrations WHERE app = 'django_cron';
```

## Step 9: Drop the django_cron table
```
DROP TABLE django_cron_cronjoblog;
```

## Step 10: Run migrations for admin and django_cron
```
python manage_mo.py migrate admin
python manage_mo.py migrate django_cron
```

## Step 11: Run migrations for mooring
```
python manage_mo.py migrate mooring
```
0166 to 0175 must all be OK.

## Step 12: Run the remaining migrations
```
python manage_mo.py migrate
python manage_mo.py check
```
`check` must end with `System check identified no issues`.

## Step 13: Update the database statistics
In `psql` on the new database:
```
ANALYZE;
```

## Step 14: Copy the staff groups
The new system keeps its staff groups in its own tables, so the members must be copied from Ledger. `Mooring Admin` and `Mooring Inventory` are copied by the script. `Payments Officers` is only created empty: its members are added by hand.

In the new pod, open the shell:
```
python manage_mo.py shell
```
Paste this, then press Enter twice:
```
from django.db import connections
from ledger_api_client.managed_models import SystemGroup, SystemGroupPermission
cur = connections['ledger_db'].cursor()
SystemGroup.objects.get_or_create(name='Payments Officers')
for name in ['Mooring Admin', 'Mooring Inventory']:
    group, created = SystemGroup.objects.get_or_create(name=name)
    cur.execute('select ug.emailuser_id from accounts_emailuser_groups ug join auth_group g on g.id = ug.group_id where g.name = %s', [name])
    for row in cur.fetchall():
        SystemGroupPermission.objects.get_or_create(system_group=group, emailuser_id=row[0])
    print(name, SystemGroupPermission.objects.filter(system_group=group).count())
```
It is safe to run twice.

Then add the `Payments Officers` members by hand in the admin site.
