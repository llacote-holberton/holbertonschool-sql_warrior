# TP - SQL - Manga

A shop that rents mangas wants to modernise how it follows its activity. It has clients, invoices, mangas, mangakas, genres and several rental types.

The mission: create and query this database to answer business needs, such as browsing the catalogue, analysing rentals, computing the turnover and updating data.

# Learning objectives

* Write selection queries with `WHERE`, `LIKE`, `IN` and `ORDER BY`
* Use calculations and aggregate functions: `COUNT`, `SUM`, `AVG`, `MAX`
* Join several tables
* Produce cross analyses with `CASE WHEN`
* Run action queries: `INSERT`, `UPDATE`, `DELETE`

# Database

Database `tp_manga`, tables:

* `clients`
* `factures`
* `table_location`
* `mangas`
* `genres_manga`
* `mangakas`
* `types_location`

## Setup

The two scripts come from the project statement. Run them in this order, from this directory (prefix with `sudo` if your configuration requires it).

1. Create the database and its tables with [`TP_SQL_Manga_DDL.sql`](TP_SQL_Manga_DDL.sql). It drops any existing `tp_manga` database first.

   ```sh
   mysql -u root -p < TP_SQL_Manga_DDL.sql
   ```

   Expected output: the seven tables, then `✔️ Script exécuté avec succès`.

2. Load the test data with [`TP_SQL_Manga_dump_data.sql`](TP_SQL_Manga_dump_data.sql):

   ```sh
   mysql -u root -p tp_manga < TP_SQL_Manga_dump_data.sql
   ```

   Expected output:

   ```
   nb_clients
   12
   nb_mangas
   24
   nb_locations
   25
   ```

The data holds non-Latin-1 characters (for example `Gotōge`): the server must use `utf8mb4`, the default of MySQL 8.0. On an older MySQL or on MariaDB, start the server with `--character-set-server=utf8mb4`, otherwise step 2 fails with `ERROR 1366 Incorrect string value`.

# Tasks

| # | Task | File |
|---|---|---|
| 0 | Quiz - basic SQL commands | — |
| 1 to 20 | Exercises 1 to 20 | `task_1.sql` to `task_20.sql` |
