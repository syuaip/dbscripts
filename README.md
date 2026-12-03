# dbscripts

Hands-on demo scripts for **SQL Server** and **MySQL**, covering performance tuning, storage, and data protection.

> ⚠️ **Non-production use only.** These scripts create, load, fragment, shrink, and drop databases. Use a test instance.

## Contents

| File | Engine | Purpose |
|---|---|---|
| `Demo-Fragment.sql` | SQL Server | Lab on indexing, compression, fragmentation, and statistics. It also generates workload you can watch in Performance Insights, PerfMon, or RPDCLI. |
| `MySQL-columnencryptiontest.sql` | MySQL 8.x | Column encryption with `AES_ENCRYPT` / `AES_DECRYPT`, plus schema encryption at rest |
| `LICENSE` | — | GPL-3.0 |

## Demo-Fragment.sql

Creates the database `DemoFragment` with two tables. `tbl_SAMPLE` is narrow. `tbl_SAMPLE2` is wide, at about one row per page. Each table gets about 35K rows. The script also adds three load procedures: `TypicalLoadSample`, `TypicalLoadSample2`, and `IntroduceCPULoad` (180 s of CPU load).

Run it **one section at a time** in SSMS or sqlcmd. It relies on the `GO <n>` batch repeat, which only those clients support.

| Sections | Topic |
|---|---|
| #1–#5 | Setup, data load, and workload procedures |
| #6–#12 | Baseline query I/O, then the same query after adding indexes |
| #13–#17 | Estimating, enabling, and disabling `PAGE`/`ROW` compression |
| #18–#22 | Causing fragmentation with deletes, inserts, and shrink, then fixing it with `ALTER INDEX … REBUILD` |
| #23–#25 | Inspecting and updating statistics |
| #26–#27 | Cleanup (commented out) |

To generate load while you monitor:

```sql
EXEC dbo.TypicalLoadSample;
GO 5000
```

## MySQL-columnencryptiontest.sql

Shows three things: schema encryption (`DEFAULT ENCRYPTION='y'`, which needs a keyring), reversible encryption of phone numbers, and encryption of SSNs with a SHA2-derived key.

**Known issues:**
- `@CREATE SCHEMA` has a stray `@`.
- `phone varchar(2)` is too short. It should be `VARCHAR(20)`.
- Use `VARBINARY` rather than `BINARY(32)`, which pads values and can break decryption.
- In modes that use an IV, it must be at least 16 bytes.

## Usage

```bash
git clone https://github.com/syuaip/dbscripts.git
```

Open the scripts in SSMS or MySQL Workbench and run them against a test instance.

## License

GPL-3.0. Provided "as is" with no warranty.
