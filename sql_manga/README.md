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

Create it with the DDL script of the project, then load the data set:

```sh
mysql -u root -p < TP_SQL_Manga_DDL.sql
```

# Tasks

| # | Task | File |
|---|---|---|
| 0 | Quiz - basic SQL commands | — |
| 1 to 20 | Exercises 1 to 20 | `task_1.sql` to `task_20.sql` |
