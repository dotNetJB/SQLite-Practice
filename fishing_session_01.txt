Fishing Practice - Session 01

SQLite version 3.55.0 2026-12-07 14:18:39
Enter ".help" for usage hints.
SQLite-3.55 Fishing_practice.db-> SELECT *
                              ;-> FROM catches
                              ;-> WHERE species IS NOT NULL;
╭────┬──────────┬──────┬─────────────┬────────┬─────────────────────┬─────────┬───────────╮
│ id │ species  │ bait │    lure     │ inches │      caught_at      │ trip_id │ angler_id │
╞════╪══════════╪══════╪═════════════╪════════╪═════════════════════╪═════════╪═══════════╡
│  1 │ Trout    │ Worm │ NULL        │   18.5 │ 2026-03-14 08:30:00 │       1 │         1 │
│  2 │ Bass     │ NULL │ Spinnerbait │   15.0 │ 2025-06-22 12:45:00 │       2 │         2 │
│  3 │ Carp     │ Corn │ Crankbait   │   24.0 │ 2024-09-07 14:20:00 │       3 │         1 │
│  4 │ Bluegill │ NULL │ NULL        │ NULL   │ 2026-11-19 07:15:00 │       4 │         4 │
╰────┴──────────┴──────┴─────────────┴────────┴─────────────────────┴─────────┴───────────╯
SQLite-3.55 Fishing_practice.db-> SELECT bait
                              ;-> FROM catches
                              ;-> WHERE bait IS NULL
                              ;-> ORDER BY species ASC;
╭──────╮
│ bait │
╞══════╡
│ NULL │
│ NULL │
╰──────╯
SQLite-3.55 Fishing_practice.db-> SELECT bait
                              ;-> FROM catches
                              ;-> WHERE bait IS NOT NULL
                              ;-> ORDER BY species ASC;
╭──────╮
│ bait │
╞══════╡
│ Corn │
│ Worm │
╰──────╯
SQLite-3.55 Fishing_practice.db-> SELECT species, bait
                              ;-> FROM catches
                              ;-> WHERE bait IS NULL
                              ;-> ORDER BY species ASC;
╭──────────┬──────╮
│ species  │ bait │
╞══════════╪══════╡
│ Bass     │ NULL │
│ Bluegill │ NULL │
╰──────────┴──────╯
SQLite-3.55 Fishing_practice.db-> SELECT species, bait
                              ;-> FROM catches
                              ;-> ORDER BY species ASC;
╭──────────┬──────╮
│ species  │ bait │
╞══════════╪══════╡
│ Bass     │ NULL │
│ Bluegill │ NULL │
│ Carp     │ Corn │
│ Trout    │ Worm │
╰──────────┴──────╯
SQLite-3.55 Fishing_practice.db-> SELECT bait AS bread
                              ;-> FROM catches
                              ;-> WHERE species = 'Bluegill';
╭───────╮
│ bread │
╞═══════╡
│ NULL  │
╰───────╯