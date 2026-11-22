# Module 4 — Data Integrity, Constraints & Edge Triggers

## Learning objectives

By the end of this module, I can:

1. Define tables using `NOT NULL`, `UNIQUE`, `CHECK`, `PRIMARY KEY`,
   `FOREIGN KEY`, and SQLite `STRICT` typing.
2. Use generated columns to derive values in the database engine.
3. Use triggers to enforce domain rules and maintain alarm and audit records.
4. Use DML `UPSERT` (`ON CONFLICT`) to make edge ingestion replay-safe.
5. Explain how access control differs between a database server and an
   embedded SQLite database.

## Table of contents

- [Module setup and schema](#module-setup-and-schema)
- [Task A — Study unconstrained data and integrity layers](#task-a--study-unconstrained-data-and-integrity-layers)
- [Task B — Share and discuss](#task-b--share-and-discuss)
- [Task 1 — Prove the constraints work](#task-1--prove-the-constraints-work)
- [Task 2 — Idempotent edge ingestion with UPSERT](#task-2--idempotent-edge-ingestion-with-upsert)
- [Task 3 — Triggers for alarms and audit](#task-3--triggers-for-alarms-and-audit)
- [Task 4 — Access control without a server](#task-4--access-control-without-a-server)
- [Task 5 — Break your own alarm](#task-5--break-your-own-alarm)
- [Personal reflection](#personal-reflection)

## Module setup and schema

This lab models machine-shop telemetry stored locally in SQLite. The database
enforces integrity close to the data, even when the edge gateway is offline.

The connection used to create the schema enabled foreign-key enforcement.
SQLite foreign-key enforcement is per connection, so applications must enable
it on each connection that writes data.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE sensor(
    sensor_id   INTEGER PRIMARY KEY,
    machine_id  TEXT    NOT NULL,
    metric      TEXT    NOT NULL CHECK (metric IN ('temp_c','vib_rms','spindle_load')),
    unit        TEXT    NOT NULL,
    UNIQUE (machine_id, metric)
) STRICT;

CREATE TABLE reading(
    reading_id  INTEGER PRIMARY KEY,
    sensor_id   INTEGER NOT NULL REFERENCES sensor(sensor_id),
    ts          TEXT    NOT NULL,
    value       REAL    NOT NULL,
    interval_s  INTEGER NOT NULL CHECK (interval_s > 0),
    energy_j    REAL    GENERATED ALWAYS AS (value * interval_s) VIRTUAL,
    CHECK (value >= -273.15 AND value <= 5000)
) STRICT;
```

The `sensor` table uses a primary key, required fields, an allowed-metric
domain, and a composite uniqueness constraint. The `reading` table references
its sensor, requires a positive interval, restricts values to the configured
range, and calculates `energy_j` as a virtual generated column.

## Task A — Study unconstrained data and integrity layers

The module prompt asks for a scratch-table demonstration of unconstrained
SQLite accepting suspicious values, followed by constrained inserts and
experiments with `NULL`. That separate scratch-table exercise and pod
discussion were not captured in the current database evidence.

The integrity layers relevant to the schema are:

| Layer | Question | Mechanisms used here |
|---|---|---|
| Entity integrity | Is each row identifiable and complete? | `PRIMARY KEY`, `NOT NULL`, `UNIQUE` |
| Referential integrity | Does a relationship point to an existing row? | `FOREIGN KEY` |
| Domain integrity | Is a value valid for the domain? | `CHECK`, `STRICT`, generated columns, triggers |

`CHECK` rules must be considered alongside nullability: in SQLite, a `CHECK`
expression that evaluates to `NULL` does not fail. Required values therefore
also need `NOT NULL` where nulls are not acceptable.

## Task B — Share and discuss

The prompt asks for pod discussion and notes in `integrity-notes.md`. No pod
discussion or separate notes file was captured as part of this evidence.

## Task 1 — Prove the constraints work

The valid inserts created two sensors and a temperature reading. The query
shows the virtual column computed `41.5 * 1 = 41.5`.

```sql
INSERT INTO sensor
VALUES (1,'cnc-01','temp_c','degC'), (2,'cnc-01','vib_rms','mm/s');

INSERT INTO reading(sensor_id, ts, value, interval_s)
VALUES (1,'2026-03-01 08:00:00', 41.5, 1);

SELECT reading_id, sensor_id, ts, value, interval_s, energy_j
FROM reading
WHERE reading_id = 1;
```

```text
reading_id  sensor_id          ts           value  interval_s  energy_j
----------  ---------  -------------------  -----  ----------  --------
         1          1  2026-03-01 08:00:00   41.5           1      41.5
```

Each invalid statement was run separately and rejected:

### Domain `CHECK` — impossible temperature

```sql
INSERT INTO reading(sensor_id, ts, value, interval_s)
VALUES (1,'2026-03-01 08:00:01', 9000, 1);
```

```text
Error near line 5: CHECK constraint failed: value >= -273.15 AND value <= 5000
```

### `STRICT` typing — text supplied for a `REAL`

```sql
INSERT INTO reading(sensor_id, ts, value, interval_s)
VALUES (1,'2026-03-01 08:00:02', 'hot', 1);
```

```text
Error near line 7: cannot store TEXT value in REAL column reading.value
```

### Referential integrity — sensor does not exist

```sql
INSERT INTO reading(sensor_id, ts, value, interval_s)
VALUES (99,'2026-03-01 08:00:03', 40, 1);
```

```text
Error near line 9: FOREIGN KEY constraint failed
```

### Entity integrity — duplicate machine and metric

```sql
INSERT INTO sensor
VALUES (3,'cnc-01','temp_c','degC');
```

```text
Error near line 11: UNIQUE constraint failed: sensor.machine_id, sensor.metric
```

## Task 2 — Idempotent edge ingestion with UPSERT

The natural key `(sensor_id, ts)` is enforced with a unique index. Replaying a
corrected reading updates the existing row instead of creating a duplicate:

```sql
CREATE UNIQUE INDEX ux_reading_sensor_ts
ON reading(sensor_id, ts);

INSERT INTO reading(sensor_id, ts, value, interval_s)
VALUES (1,'2026-03-01 08:00:00', 41.7, 1)
ON CONFLICT(sensor_id, ts) DO UPDATE SET value = excluded.value;
```

The resulting row and generated value are:

```sql
SELECT sensor_id, ts, value, energy_j
FROM reading
WHERE sensor_id = 1;

SELECT COUNT(*) AS rows_for_key
FROM reading
WHERE sensor_id = 1 AND ts = '2026-03-01 08:00:00';
```

```text
sensor_id          ts           value  energy_j
---------  -------------------  -----  --------
        1  2026-03-01 08:00:00   41.7      41.7

rows_for_key
------------
           1
```

The SQL upsert and one-row result were verified. The module prompt also asks
for a Python `executemany` CSV ingestion script run twice; that script and
double-run evidence were not captured.

## Task 3 — Triggers for alarms and audit

The alarm table stores threshold events. The audit table stores each changed
reading value and a timestamp.

```sql
CREATE TABLE alarm(
    alarm_id  INTEGER PRIMARY KEY,
    sensor_id INTEGER NOT NULL REFERENCES sensor(sensor_id),
    ts        TEXT NOT NULL,
    value     REAL NOT NULL,
    reason    TEXT NOT NULL
) STRICT;

CREATE TABLE audit(
    audit_id  INTEGER PRIMARY KEY,
    reading_id INTEGER NOT NULL,
    old_value REAL,
    new_value REAL,
    changed_at TEXT NOT NULL DEFAULT (datetime('now'))
) STRICT;

CREATE TRIGGER trg_vib_alarm
AFTER INSERT ON reading
FOR EACH ROW
WHEN NEW.value > 2.0
 AND (SELECT metric FROM sensor WHERE sensor_id = NEW.sensor_id) = 'vib_rms'
BEGIN
    INSERT INTO alarm(sensor_id, ts, value, reason)
    VALUES (NEW.sensor_id, NEW.ts, NEW.value, 'vibration over 2.0 mm/s');
END;

CREATE TRIGGER trg_reading_audit
AFTER UPDATE OF value ON reading
FOR EACH ROW
BEGIN
    INSERT INTO audit(reading_id, old_value, new_value)
    VALUES (NEW.reading_id, OLD.value, NEW.value);
END;
```

In the recorded test, a vibration reading of `2.5` raised an alarm. Updating
that reading to `2.6` created an audit row:

```sql
INSERT INTO reading(sensor_id, ts, value, interval_s)
VALUES (2, '2026-03-01 08:01:00', 2.5, 1);

UPDATE reading
SET value = 2.6
WHERE sensor_id = 2 AND ts = '2026-03-01 08:01:00';
```

```text
alarm_id  sensor_id          ts           value          reason
--------  ---------  -------------------  -----  -----------------------
       1          2  2026-03-01 08:01:00    2.5  vibration over 2.0 mm/s

audit_id  reading_id  old_value  new_value      changed_at
--------  ----------  ---------  ---------  -------------------
       1           2        2.5        2.6  2026-11-19 08:33:14
```

The final reading value is `2.6`; its generated `energy_j` is also `2.6`.
The prompt additionally requests measuring a 10,000-row ingest with and
without the alarm trigger. That performance measurement was not captured.

## Task 4 — Access control without a server

SQLite has no `GRANT`; a view can expose a limited reporting subset. The view
was created while the database was writable:

```sql
CREATE VIEW machine_health AS
SELECT s.machine_id, s.metric, MAX(r.value) AS peak, COUNT(*) AS n
FROM sensor s
JOIN reading r USING(sensor_id)
GROUP BY s.machine_id, s.metric;

SELECT * FROM machine_health ORDER BY machine_id, metric;
```

```text
machine_id  metric   peak  n
----------  -------  ----  -
cnc-01      temp_c   41.7  1
cnc-01      vib_rms   2.6  1
```

The prompt's file-level `chmod` commands are for POSIX systems and were not
run in this Windows workspace. The Windows read-only file attribute was used
as the file-level equivalent, then cleared to restore write access:

```powershell
attrib +R Module04\edge.db
sqlite3 Module04\edge.db "CREATE TABLE permission_probe(id INTEGER);"
attrib -R Module04\edge.db
```

The attempted write failed; write access was restored (`IsReadOnly: False`):

```text
Windows read-only attribute: True
write_exit=1
Error in 3rd command line argument: attempt to write a readonly database
IsReadOnly: False
```

Read-only connection mode allowed reads and rejected writes:

```sh
sqlite3 "file:Module04/edge.db?mode=ro" "SELECT COUNT(*) FROM reading;"
sqlite3 "file:Module04/edge.db?mode=ro" "DELETE FROM reading;"
```

```text
2
Error in 3rd command line argument: attempt to write a readonly database
```

With PostgreSQL, an administrator can create a reporting role, grant it
`SELECT` on the view, and deny access to underlying tables; clients connect
through the database server. File permissions are reasonable for this local,
single-user embedded database because the operating system controls access to
the database file. They are not enough for a multi-tenant web app, where
requests often share one application database identity and file permissions
cannot distinguish tenants. Tenant isolation should instead use database
roles or row-level security together with application authorization.

## Task 5 — Break your own alarm

The alarm trigger was temporarily switched to `BEFORE INSERT`, and a probe
checked whether the pending reading was visible from within the trigger.
The comparison produced:

```text
timing  sensor_id          ts           reading_visible
------  ---------  -------------------  ---------------
AFTER           2  2026-03-01 08:03:00                1
BEFORE          2  2026-03-01 08:02:00                0
```

Both timings could insert an alarm using `NEW` values, but the row was
queryable during the `AFTER` trigger and not during the `BEFORE` trigger. The
test was rolled back: no probe table, test readings, or test alarms remain.
The database's `trg_vib_alarm` is restored to `AFTER INSERT`.

`AFTER` is the appropriate default here because an alarm is a side effect of
a reading that has been inserted. It makes the ordering clear and avoids
recording an alarm for a row that may not be accepted. A `BEFORE` trigger is
more appropriate when logic needs to validate or reject a write before it
proceeds.

## Personal reflection

I learned that integrity constraints are useful because they make invalid
data fail at the database boundary instead of relying on every application
path to validate it. Seeing SQLite reject the impossible value, invalid
type, missing sensor, and duplicate sensor made the different integrity
layers concrete. The upsert showed how a unique natural key can make replayed
ingestion update the existing reading, while generated columns and triggers
keep derived values, alarms, and audit entries consistent. The access-control
exercise also showed that SQLite's read-only modes and operating-system file
permissions are useful for a local database, but do not replace per-user and
per-tenant authorization in a server application.
