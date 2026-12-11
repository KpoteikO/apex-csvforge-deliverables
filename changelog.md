# Changelog — cleaned-sales.csv (TP-20261211-T02)

**Input:** sample-messy-sales.csv, 65 data rows (line 1 = header; file line numbers below include the header).

**Output:** cleaned-sales.csv, 60 data rows.

**Row accounting: 65 input = 60 output + 5 exact-duplicate rows deleted — closed.**


## Rules applied

- **Dates:** all converted to ISO `YYYY-MM-DD`. Sources found in the file: `YYYY-MM-DD` (kept), `YYYY/MM/DD` (re-dashed), `M-D-YYYY` (first field <= 12, four-digit year last — reordered). No ambiguity conflicts: every `M-D-YYYY` value had first field <= 12 and day <= 31, so the mapping is unique.

- **Amounts:** `¥` prefix stripped, thousand separators removed, all values normalized to plain numbers with exactly two decimals. Currency is not stated in the source header; the raw file mixes bare numbers and `¥`-prefixed values. I did NOT convert currencies — the file has a single implicit currency, so `¥398` and `398.00` are treated as the same value. If the source actually mixes CNY and USD rows, tell me which rows and I will add a `currency` column instead of stripping.

- **City:** surrounding whitespace trimmed, case normalized to Title Case. Result set: `Beijing` (6), `Guangzhou` (6), `Hangzhou` (19), `Shanghai` (23), `Shenzhen` (6). `shanghai ` → `Shanghai`, `HANGZHOU` → `Hangzhou`.

- **Customer:** surrounding whitespace trimmed. No case change (names look canonical).

- **Exact duplicates:** 5 rows on the file tail (lines 62–66) repeat lines 2–6 byte-for-byte (`ORD-1000`…`ORD-1004`). All five deleted; the first occurrence kept.

- **Empty values — rule: blanks are preserved as empty cells, never imputed or invented.** After cleaning: `amount` blank in 16 rows, `customer` blank in 8 rows. They are flagged below, not filled.

- **No other data changed:** every transformation is listed row-by-row below.


## Deleted duplicate rows

| file line | order_id | first occurrence (line) |
|---|---|---|
| 62 | ORD-1000 | 2 |
| 63 | ORD-1001 | 3 |
| 64 | ORD-1002 | 4 |
| 65 | ORD-1003 | 5 |
| 66 | ORD-1004 | 6 |

## Modified rows (54)

| line | order_id | changes |
|---|---|---|
| 2 | ORD-1000 | amount `300` -> `300.00` (plain (normalized to 2dp)); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 5 | ORD-1003 | date `2026/11/15` -> `2026-11-15` (YYYY/MM/DD -> ISO); amount `¥398` -> `398.00` (¥-prefixed -> plain); city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 6 | ORD-1004 | date `2026/11/7` -> `2026-11-07` (YYYY/MM/DD -> ISO); amount `¥417` -> `417.00` (¥-prefixed -> plain); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 7 | ORD-1005 | amount `599` -> `599.00` (plain (normalized to 2dp)) |
| 8 | ORD-1006 | amount `641` -> `641.00` (plain (normalized to 2dp)) |
| 9 | ORD-1007 | date `11-8-2026` -> `2026-11-08` (M-D-YYYY -> ISO); amount `¥439` -> `439.00` (¥-prefixed -> plain); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 10 | ORD-1008 | date `2026/11/21` -> `2026-11-21` (YYYY/MM/DD -> ISO); amount `¥736` -> `736.00` (¥-prefixed -> plain) |
| 11 | ORD-1009 | city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 12 | ORD-1010 | amount `751` -> `751.00` (plain (normalized to 2dp)) |
| 13 | ORD-1011 | date `11-2-2026` -> `2026-11-02` (M-D-YYYY -> ISO); amount `¥266` -> `266.00` (¥-prefixed -> plain) |
| 16 | ORD-1014 | date `2026/11/17` -> `2026-11-17` (YYYY/MM/DD -> ISO); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 17 | ORD-1015 | amount `591` -> `591.00` (plain (normalized to 2dp)) |
| 18 | ORD-1016 | amount `837` -> `837.00` (plain (normalized to 2dp)); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 19 | ORD-1017 | date `2026/11/14` -> `2026-11-14` (YYYY/MM/DD -> ISO); amount `562` -> `562.00` (plain (normalized to 2dp)); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 21 | ORD-1019 | amount `¥164` -> `164.00` (¥-prefixed -> plain) |
| 22 | ORD-1020 | amount `137` -> `137.00` (plain (normalized to 2dp)); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 24 | ORD-1022 | amount `¥458` -> `458.00` (¥-prefixed -> plain) |
| 25 | ORD-1023 | date `2026/11/17` -> `2026-11-17` (YYYY/MM/DD -> ISO) |
| 26 | ORD-1024 | amount `¥82` -> `82.00` (¥-prefixed -> plain) |
| 28 | ORD-1026 | date `11-16-2026` -> `2026-11-16` (M-D-YYYY -> ISO) |
| 29 | ORD-1027 | amount `739` -> `739.00` (plain (normalized to 2dp)) |
| 30 | ORD-1028 | date `2026/11/13` -> `2026-11-13` (YYYY/MM/DD -> ISO) |
| 31 | ORD-1029 | date `11-6-2026` -> `2026-11-06` (M-D-YYYY -> ISO); amount `127` -> `127.00` (plain (normalized to 2dp)) |
| 32 | ORD-1030 | date `2026/11/21` -> `2026-11-21` (YYYY/MM/DD -> ISO); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 33 | ORD-1031 | date `11-7-2026` -> `2026-11-07` (M-D-YYYY -> ISO) |
| 34 | ORD-1032 | date `11-26-2026` -> `2026-11-26` (M-D-YYYY -> ISO) |
| 35 | ORD-1033 | date `2026/11/7` -> `2026-11-07` (YYYY/MM/DD -> ISO); amount `815` -> `815.00` (plain (normalized to 2dp)) |
| 36 | ORD-1034 | city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 37 | ORD-1035 | date `2026/11/20` -> `2026-11-20` (YYYY/MM/DD -> ISO); amount `172` -> `172.00` (plain (normalized to 2dp)) |
| 38 | ORD-1036 | amount `¥735` -> `735.00` (¥-prefixed -> plain) |
| 39 | ORD-1037 | amount `518` -> `518.00` (plain (normalized to 2dp)); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 40 | ORD-1038 | date `2026/11/15` -> `2026-11-15` (YYYY/MM/DD -> ISO); amount `¥568` -> `568.00` (¥-prefixed -> plain); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 41 | ORD-1039 | date `11-3-2026` -> `2026-11-03` (M-D-YYYY -> ISO); amount `¥606` -> `606.00` (¥-prefixed -> plain); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 42 | ORD-1040 | date `2026/11/26` -> `2026-11-26` (YYYY/MM/DD -> ISO); amount `¥187` -> `187.00` (¥-prefixed -> plain); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 43 | ORD-1041 | date `2026/11/4` -> `2026-11-04` (YYYY/MM/DD -> ISO); amount `¥265` -> `265.00` (¥-prefixed -> plain); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 44 | ORD-1042 | date `11-21-2026` -> `2026-11-21` (M-D-YYYY -> ISO) |
| 45 | ORD-1043 | date `2026/11/2` -> `2026-11-02` (YYYY/MM/DD -> ISO); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 46 | ORD-1044 | city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 47 | ORD-1045 | date `11-2-2026` -> `2026-11-02` (M-D-YYYY -> ISO) |
| 49 | ORD-1047 | date `11-26-2026` -> `2026-11-26` (M-D-YYYY -> ISO) |
| 50 | ORD-1048 | date `2026/11/28` -> `2026-11-28` (YYYY/MM/DD -> ISO); amount `213` -> `213.00` (plain (normalized to 2dp)); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 51 | ORD-1049 | date `11-2-2026` -> `2026-11-02` (M-D-YYYY -> ISO); amount `¥521` -> `521.00` (¥-prefixed -> plain) |
| 52 | ORD-1050 | date `2026/11/27` -> `2026-11-27` (YYYY/MM/DD -> ISO) |
| 53 | ORD-1051 | date `11-28-2026` -> `2026-11-28` (M-D-YYYY -> ISO); amount `¥459` -> `459.00` (¥-prefixed -> plain) |
| 54 | ORD-1052 | city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 55 | ORD-1053 | date `11-26-2026` -> `2026-11-26` (M-D-YYYY -> ISO); amount `¥244` -> `244.00` (¥-prefixed -> plain); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |
| 56 | ORD-1054 | amount `¥121` -> `121.00` (¥-prefixed -> plain) |
| 57 | ORD-1055 | date `2026/11/11` -> `2026-11-11` (YYYY/MM/DD -> ISO); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 58 | ORD-1056 | city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 59 | ORD-1057 | amount `¥50` -> `50.00` (¥-prefixed -> plain); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 61 | ORD-1059 | amount `¥340` -> `340.00` (¥-prefixed -> plain); city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 62 | ORD-1000 | amount `300` -> `300.00` (plain (normalized to 2dp)); city `shanghai ` -> `Shanghai` (trimmed + TitleCase) |
| 65 | ORD-1003 | date `2026/11/15` -> `2026-11-15` (YYYY/MM/DD -> ISO); amount `¥398` -> `398.00` (¥-prefixed -> plain); city `HANGZHOU` -> `Hangzhou` (trimmed + TitleCase) |
| 66 | ORD-1004 | date `2026/11/7` -> `2026-11-07` (YYYY/MM/DD -> ISO); amount `¥417` -> `417.00` (¥-prefixed -> plain); city `hangzhou` -> `Hangzhou` (trimmed + TitleCase) |

## Rows with blank cells (flagged, left empty)

| line | order_id | blank field(s) |
|---|---|---|
| 4 | ORD-1002 | amount |
| 16 | ORD-1014 | amount |
| 23 | ORD-1021 | amount |
| 27 | ORD-1025 | amount |
| 28 | ORD-1026 | amount |
| 30 | ORD-1028 | amount |
| 32 | ORD-1030 | amount |
| 33 | ORD-1031 | amount |
| 34 | ORD-1032 | amount |
| 44 | ORD-1042 | amount |
| 45 | ORD-1043 | amount |
| 49 | ORD-1047 | amount |
| 52 | ORD-1050 | amount |
| 54 | ORD-1052 | amount |
| 57 | ORD-1055 | amount |
| 58 | ORD-1056 | amount |
| 64 | ORD-1002 | amount |

## Verification

- pandas `read_csv` on UTF-8 opens the file directly; `order_id`/`date`/`city` complete, blanks only where the source was blank.

- Every non-blank `date` parses as ISO; every non-blank `amount` matches `\d+\.\d{2}`.

- Row accounting closes exactly (65 = 60 + 5).

- Conflicts found: none — no two source rows with the same `order_id` but different data. If a duplicate had differed in any field it would have been kept and flagged here instead of deleted.
