# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.1] - 2026-11-28
### Added
- **Period-to-date totals** patterns - Week-to-date and quarter-to-date totals built on numeric period keys, the kind ERP systems and data warehouses often use instead of dates (`19970131` for a day, `199701` for a week, `19971` for a quarter). New fields: `DateKey` (`YYYYMMDD`, used to order the window), `YearWeekNumber` (ISO 8601 `YYYYWW`), `YearQuarterNumber` (`YYYYQ`), and the readable labels `YearWeekLabel` (`1997-W01`) and `YearQuarterLabel` (`1997-Q1`). New measures: `TotalPrice_WTD_Num` and `TotalPrice_QTD_Num`, which are cumulative over `DateKey` and restart at each new week or quarter number. The week key is built from the ISO week-numbering year (`EXTRACT(YEAROFWEEK ...)`), so days that fall in week 1 of the next year (for example, December 30-31, 1996) don't collide with the first week of the current year. The README adds a test query for each measure across the 1996/1997 year change, a table that walks through this edge case, a note that queries must group by `DateKey` (grouping by `OrderDate` as well breaks the running total), and screenshots of the output. The existing YTD/QTD/MTD measures are unchanged, and the Time Intelligence README table now mentions WTD and numeric keys.

## [1.6.0] - 2026-10-30
### Added
- **ABC classification** patterns - Rewritten on the principles of the Dynamic segmentation patterns: the A/B/C class is now a dimension built from fixed level-of-detail window fields, so it can be grouped, filtered, and counted. The source is now `lineitem` (joined to `orders` and `part`), and the pattern classifies products by yearly net sales. The class is tested on the share of sales held by the products above, so class A is never empty and tied products share a class. New patterns: rank within class (`RankInClass`, linked to the Ranking patterns), class movement (UPGRADED/DOWNGRADED/UNCHANGED/NEW/REACTIVATED), next-year class with LOST and a class migration matrix, best class to date and over all time, and Pareto by product count using an exact first-line flag. `Count_class_per_year` counts years without members as zero, and `SalesShareOfYear` returns NULL when a row spans several years. The README covers partial years (test queries use 1996–1997), thresholds from a configuration table or parameters, and query cost. The metric view in test queries is renamed to `mv_ABCClassification`, and screenshots are replaced.

## [1.5.0] - 2026-10-23
### Added
- **Calendars** patterns - Custom reporting calendars derived inline from a single date field: a month-based Fiscal Calendar (custom start month, July 1 by default, fiscal year labelled by its end year; fiscal quarters, months, start dates, and labels) and the National Retail Federation (NRF) 4-5-4 Retail Calendar (retail years, quarters, periods, and weeks including 53-week years, with `WeekCount` and `AvgWeeklySales` measures for week-normalized comparisons). The folder README explains when to materialize a calendar table instead and lists other calendar types (4-4-5, 5-4-4, 13-period, ISO 8601, broadcast); both patterns link to the Time Intelligence patterns as next steps.

## [1.4.1] - 2026-10-23
### Changed
- **Dynamic segmentation** patterns - Reworked the population counts to show how per-year counts combine across a multi-year selection. `Count_ranges` is now a plain distinct count; `Count_ranges_growth` and `Count_highest_ranges` use `partition: {include: [Year], outer_aggregate: avg}` to give the average number of members per tier per year. The README explains which business question each aggregation answers (sum across years vs. average per year), adds a second lifetime-status test query with its output, and adds a tip on rounding fractional averages for display (`Count_highest_ranges` now shows whole numbers). README snippets are aligned with `Dynamic_segmentation.yml`.

## [1.4.0] - 2026-09-21
### Added
- **Dynamic segmentation** patterns - Query-time customer segmentation into tiers by yearly sales (LOW/MEDIUM/HIGH), by year-over-year growth trajectory (DROP/STABLE/GROW/UNICORN), and by all-time highest (best-ever) tier — using measure-level `partition` (INCLUDE level-of-detail) counts.

## [1.3.0] - 2026-08-31
### Added
- **Static segmentation** patterns - Static price-band segmentation (global bands, per-category bands) and bands sourced from an external configuration table

## [1.2.0] - 2026-08-07
### Added
- **Currency conversion** pattern: convert amounts into a user-selected reporting currency using query-time parameters — single source / multiple targets, multiple sources / multiple targets, and multiple exchange-rate types (AVG/EOP). 


## [1.1.0] - 2026-08-01
### Added
- **Dynamic ranking** patterns - Basic ranking (`RANK`), Dense ranking (`DENSE_RANK`), Row number (`ROW_NUMBER`), Buckets (`NTILE`), Percentile standing (`PERCENT_RANK`), Cumulative distribution (`CUME_DIST`) — each as Global and Year (`PARTITION BY Year`) variants, with an end-to-end YAML template.
- **Static ranking** - using precomputed values, so ranks stay fixed across regrouping (works with all ranking functions).


## [1.0.0] - 2026-07-15
### Added
- Initial release of the project.
- Curated collection of Unity Catalog semantics patterns.
- **Time Intelligence patterns**: period-to-date totals (YTD/QTD/MTD), period-over-period growth (YoY/QoQ/MoM/WoW), period-to-date growth (YOYTD/QOQTD/MOMTD/WOWTD), and moving/rolling calculations.
- **Semi-additive calculations**: opening/closing balances, first/last date values, and growth-in-period.
- End-to-end YAML templates for each pattern and TPC-H / TPC-DS setup scripts.