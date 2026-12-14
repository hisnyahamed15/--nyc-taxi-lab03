# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.


## Lab 03 completed results

- Implemented load/skip/replace checksum policy, atomic monthly
  replacement, bounded range loading, and atomic CDC application.
- All 9 unit tests passed.
- January–March 2024 loaded successfully. Repeated range execution
  returned SKIP for all three months.
- Simulated failure after DELETE preserved the previous data and
  successful ledger entry; the failed attempt was recorded separately.
- Corrected January replaced successfully: final total 6 trips and
  103.00 fares across three months.
- Monthly raw counts matched the success ledger.
- February's two missing optional tip values were stored as NULL.
- dbt build passed all 17 tasks, including 12 data tests.
- Raw, fact, and daily report totals reconciled to 6 trips and 103.00.
  The unknown pickup zone appeared as Unknown.
- Timestamp window and timestamp/customer-ID paging were verified.
- CDC insert, update, delete, rollback, retry, and replay were verified.
  Final checkpoint: 6.
- Final CDC target: 101 Colombo, 102 Matara, 104 Negombo.
  Both source/target comparison queries returned zero rows.
- Used bundled synthetic fixtures in the dedicated nyc_taxi_lab03
  database.