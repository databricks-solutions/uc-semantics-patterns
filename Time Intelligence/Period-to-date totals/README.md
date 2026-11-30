# Period-to-date totals

## Introduction

A "period-to-date total" adds up activity from the start of a period up to today — like "total sales this year so far" (year-to-date). It matters because it shows real progress against a meaningful boundary: the week, month, quarter, or year. Leaders use it to track pace toward targets, compare against the same point last period, and see whether they're on track to hit goals.

Many companies don't track periods by calendar date. They work in numbered weeks and quarters, such as "week 1 of 1997" or "Q4 1996", which often come straight from an ERP or a data warehouse. This page covers both: totals based on calendar dates, and totals based on numbered periods, including the tricky weeks around New Year.


## Preparation

1. Ensure that you have created the test dataset using the [tpc-h.sql](/tpc-h.sql) script.

2. Create the basic metric view definition.
    <details>
    <summary>Basic metric view definition</summary>

    ```yaml
    version: 1.1
    comment: Unity Catalog semantics patterns

    source: orders

    joins:
      - name: customer
        source: customer
        'on': source.o_custkey = customer.c_custkey
        rely:
          at_most_one_match: true
        joins:
            - name: nation
              source: nation
              'on': customer.c_nationkey = nation.n_nationkey
              rely:
                at_most_one_match: true
              joins:
                - name: region
                  source: region
                  'on': nation.n_regionkey = region.r_regionkey
                  rely:
                    at_most_one_match: true

    fields:
      - name: RegionName
        display_name: Region Name
        expr: customer.nation.region.r_name

      - name: CountryName
        display_name: Country Name
        expr: customer.nation.n_name

      - name: CustomerName
        display_name: Customer Name
        expr: customer.c_name

      - name: MarketSegment
        display_name: Market Segment
        expr: customer.c_mktsegment

      - name: OrderDate
        display_name: Order Date
        expr: o_orderdate
        format: 
          type: date
          date_format: year_month_day
          leading_zeros: true  

      - name: Year
        display_name: Order Year
        expr: DATE_TRUNC('year', o_orderdate)
        format: 
          type: date
          date_format: year_month_day
          leading_zeros: true  

      - name: Month
        display_name: Order Month
        expr: DATE_TRUNC('month', o_orderdate)
        format: 
          type: date
          date_format: year_month_day
          leading_zeros: true  

      - name: Quarter
        display_name: Order Quarter
        expr: DATE_TRUNC('quarter', o_orderdate)
        format: 
          type: date
          date_format: year_month_day
          leading_zeros: true  

      - name: DateKey
        display_name: Order Date Key
        comment: Numeric date key in YYYYMMDD format, e.g. 19970131
        expr: CAST(DATE_FORMAT(o_orderdate, 'yyyyMMdd') AS INT)

      - name: YearQuarterNumber
        display_name: Order Year-Quarter Number
        comment: Numeric year-quarter key in YYYYQ format, e.g. 19971
        expr: YEAR(o_orderdate) * 10 + QUARTER(o_orderdate)

      - name: YearQuarterLabel
        display_name: Order Year-Quarter
        comment: Readable year-quarter label, e.g. 1997-Q1
        expr: CONCAT(YEAR(o_orderdate), '-Q', QUARTER(o_orderdate))

      - name: YearWeekNumber
        display_name: Order Year-Week Number
        comment: Numeric ISO 8601 year-week key in YYYYWW format, e.g. 199701. Uses the ISO week-numbering year, so a week spanning the year change keeps a single key
        expr: EXTRACT(YEAROFWEEK FROM o_orderdate) * 100 + WEEKOFYEAR(o_orderdate)

      - name: YearWeekLabel
        display_name: Order Year-Week
        comment: Readable ISO 8601 year-week label, e.g. 1997-W01. Uses the ISO week-numbering year, like YearWeekNumber
        expr: CONCAT(EXTRACT(YEAROFWEEK FROM o_orderdate), '-W', LPAD(WEEKOFYEAR(o_orderdate), 2, '0'))

      - name: OrderPriority
        display_name: Order Priority
        expr: o_orderpriority

      - name: ShipPriority
        display_name: Ship Priority
        expr: o_shippriority

    measures:
      - name: TotalPrice
        display_name: Total Price
        comment: Total Prices across all orders in the period
        expr: SUM(o_totalprice)
        format:
          type: currency
          currency_code: USD
          decimal_places:
            type: exact
            places: 2
          hide_group_separator: false
          abbreviation: none
    ```

    </details>


## Year-to-date total

**Sample question** - *What are the total sales since the beginning of the year?*

### Measure definition

```yaml
- name: TotalPrice_YTD
  display_name: Total Price YTD
  comment: Total Price - Year-to-Date
  expr: TotalPrice
  window:
    - order: OrderDate
      range: cumulative
      semiadditive: last
    - order: Year
      range: current
      semiadditive: last
  format:
    type: currency
    currency_code: USD
    decimal_places:
      type: exact
      places: 2
    hide_group_separator: false
    abbreviation: none
```

### Test query

```sql
SELECT OrderDate, AGG(TotalPrice), AGG(TotalPrice_YTD)
FROM mv_PeriodToDateTotals
WHERE OrderDate BETWEEN '1994-12-27' AND '1995-01-05'
GROUP BY ALL
ORDER BY OrderDate
```

<details>
<summary>Test query output</summary>

<img width="600" src="./images/year-to-date.png" alt="Test query output" />

</details>


## Quarter-to-date total

**Sample question** - *What are the total sales since the beginning of the quarter?*

### Measure definition

```yaml
- name: TotalPrice_QTD
  display_name: Total Price QTD
  comment: Total Price - Quarter-to-Date
  expr: TotalPrice
  window:
    - order: OrderDate
      range: cumulative
      semiadditive: last
    - order: Quarter
      range: current
      semiadditive: last
  format:
    type: currency
    currency_code: USD
    decimal_places:
      type: exact
      places: 2
    hide_group_separator: false
    abbreviation: none
```

### Test query

```sql
SELECT OrderDate, AGG(TotalPrice), AGG(TotalPrice_QTD)
FROM mv_PeriodToDateTotals
WHERE OrderDate BETWEEN '1995-03-27' AND '1995-04-05'
GROUP BY ALL
ORDER BY OrderDate
```

<details>
<summary>Test query output</summary>

<img width="600" src="./images/quarter-to-date.png" alt="Test query output" />

</details>


## Month-to-date total

**Sample question** - *What are the total sales since the beginning of the month?*

### Measure definition

```yaml
- name: TotalPrice_MTD
  display_name: Total Price MTD
  comment: Total Price - Month-to-Date
  expr: TotalPrice
  window:
    - order: OrderDate
      range: cumulative
      semiadditive: last
    - order: Month
      range: current
      semiadditive: last
  format:
    type: currency
    currency_code: USD
    decimal_places:
      type: exact
      places: 2
    hide_group_separator: false
    abbreviation: none
```

### Test query

```sql
SELECT OrderDate, AGG(TotalPrice), AGG(TotalPrice_MTD)
FROM mv_PeriodToDateTotals
WHERE OrderDate BETWEEN '1995-01-27' AND '1995-02-05'
GROUP BY ALL
ORDER BY OrderDate
```

<details>
<summary>Test query output</summary>

<img width="600" src="./images/month-to-date.png" alt="Test query output" />

</details>


## Period-to-date totals over numbered periods

Not every business reports on calendar dates. ERP systems, data warehouses, and planning tools often deliver periods as **numbers**: `19970131` for a day, `199701` for week 1 of 1997, `19971` for Q1 1997. That is the language the business speaks:

- **Weekly trading reviews.** Store and category managers run the business week by week and ask every morning: "How are we doing this week so far?"
- **Quarterly targets.** Finance and sales follow quarter-to-date sales against the quarterly target as the quarter builds toward the close.
- **Plans use the same numbers.** Targets, budgets, and promotions are planned per week or quarter number, so actuals must be on the same numbers to be compared with plan.

> [!IMPORTANT]
> The measures work exactly like the date-based ones above: sales are added up day by day in `DateKey` order and start again from zero when `YearWeekNumber` or `YearQuarterNumber` changes. Each period number includes the year, so "week 1" or "Q1" of different years are never mixed up.
>
> Show the results by day using `DateKey`. If you also show the calendar date (`OrderDate`) next to it, every day is treated as a separate group and the running total never adds up. Showing the week or quarter number, or its label, next to the day is fine.


## Week-to-date total over numbered weeks

**Sample question** - *How much have we sold so far this week, also in the week between Christmas and New Year?*

**Why it matters** - The weekly sales review is the heartbeat of retail and distribution. On a Wednesday, the week-to-date total tells a manager how much of the weekly target is already in. It must keep building across New Year, because customers, stores, and warehouses don't stop on December 31.

### Measure definition

```yaml
- name: TotalPrice_WTD_Num
  display_name: Total Price WTD (numeric key)
  comment: Total Price - Week-to-Date over numeric keys (ISO weeks, Mon-Sun)
  expr: TotalPrice
  window:
    - order: DateKey
      range: cumulative
      semiadditive: last
    - order: YearWeekNumber
      range: current
      semiadditive: last
  format:
    type: currency
    currency_code: USD
    decimal_places:
      type: exact
      places: 2
    hide_group_separator: false
    abbreviation: none
```

### Where the week turns over at New Year

**Why it matters** - Weeks run Monday to Sunday and do **not** turn over on January 1. The week from Monday, December 30, 1996 to Sunday, January 5, 1997 is officially **week 1 of 1997** (ISO 8601 standard), even though two of its days fall in December 1996. Getting this boundary right is what keeps the holiday week, often one of the busiest of the year, in one piece.

| Order date | Calendar year | Week number | Simple "year + week" label | Correct week label |
| ---------- | ------------- | ----------- | -------------------------- | ------------------ |
| 1996-12-29 | 1996          | 52          | 199652                     | 199652             |
| 1996-12-30 | 1996          | 1           | **199601** 🔴              | 199701             |
| 1996-12-31 | 1996          | 1           | **199601** 🔴              | 199701             |
| 1997-01-01 | 1997          | 1           | 199701                     | 199701             |

If the week label is built from the calendar year, December 30 and 31 are labelled `199601`, the first week of January 1996. The weekly report then goes wrong in two ways:

- **Last year's sales leak in.** On December 30, 1996, "sales this week" also includes the sales of January 1–7, 1996.
- **The week is cut in half.** On January 1, 1997, the total starts again from zero, in the middle of the week.

`YearWeekNumber` avoids this by taking the year the week belongs to, not the calendar year of each day. Monday, December 30 to Sunday, January 5 stays one week, `199701`, and the total builds up across New Year as the business expects.

> [!TIP]
> If your business counts weeks differently, for example Sunday to Saturday or by a retail calendar, build the week number from that calendar instead. See [Calendars](../../Calendars/).

### Test query

```sql
SELECT DateKey, YearWeekNumber, YearWeekLabel, AGG(TotalPrice), AGG(TotalPrice_WTD_Num)
FROM mv_PeriodToDateTotals
WHERE DateKey BETWEEN 19961226 AND 19970107
GROUP BY ALL
ORDER BY DateKey
```

<details>
<summary>Test query output</summary>

<img width="1000" src="./images/week-to-date-numeric.png" alt="Test query output" />

</details>


## Quarter-to-date total over numbered quarters

**Sample question** - *How much have we sold so far this quarter?*

**Why it matters** - Quarterly results drive budget reviews, sales bonuses, and earnings reporting. On any day of the quarter, quarter-to-date sales show how much is already booked toward the quarterly target. The total must start fresh on the first day of every quarter, including January 1, when the year changes too.

### Measure definition

```yaml
- name: TotalPrice_QTD_Num
  display_name: Total Price QTD (numeric key)
  comment: Total Price - Quarter-to-Date over numeric keys
  expr: TotalPrice
  window:
    - order: DateKey
      range: cumulative
      semiadditive: last
    - order: YearQuarterNumber
      range: current
      semiadditive: last
  format:
    type: currency
    currency_code: USD
    decimal_places:
      type: exact
      places: 2
    hide_group_separator: false
    abbreviation: none
```

### Test query

The query covers the days around New Year. Sales keep adding up through the end of Q4 1996 (`19964`, shown as `1996-Q4`) and start again from zero on January 1, 1997, the first day of Q1 1997 (`19971`, shown as `1997-Q1`).

```sql
SELECT DateKey, YearQuarterNumber, YearQuarterLabel, AGG(TotalPrice), AGG(TotalPrice_QTD_Num)
FROM mv_PeriodToDateTotals
WHERE DateKey BETWEEN 19961227 AND 19970105
GROUP BY ALL
ORDER BY DateKey
```

<details>
<summary>Test query output</summary>

<img width="1000" src="./images/quarter-to-date-numeric.png" alt="Test query output" />

</details>


## End-to-end template

The end-to-end reference implementation can be found in the [Period-to-date totals](./Period-to-date%20totals.yml) YAML file.
