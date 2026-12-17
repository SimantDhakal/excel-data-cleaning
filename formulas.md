# Excel Formulas Practised

Portfolio project by Simant Dhakal (December 2026). Example formulas from synthetic sales data practice, with notes on when to use each.

## Clean text: TRIM and PROPER
`=PROPER(TRIM(A2))`
- Use when: names or cities have extra spaces and inconsistent capitalization, for example "  bARRIE " should become "Barrie".
- After cleaning, use Paste Special > Values to replace the formulas with fixed text before sorting or grouping.

## Look up a product name: XLOOKUP with IFNA
`=IFNA(XLOOKUP(A2, Products!$A:$A, Products!$B:$B), "Not found")`
- Use when: you need the product name for an order's product_id, and you want a clear "Not found" instead of #N/A when the ID is missing.
- IFNA catches the not-found error so missing IDs are easy to filter and investigate.

## Look up a value: INDEX + MATCH
`=IFNA(INDEX(Products!$B:$B, MATCH(A2, Products!$A:$A, 0)), "Not found")`
- Use when: XLOOKUP is not available, or the lookup column is not the first column of the table.
- MATCH with 0 means exact match; INDEX returns the value at that row.

## Revenue for one city: SUMIFS
`=SUMIFS(Orders!$G:$G, Orders!$C:$C, "Barrie")`
- Use when: answering "What was total revenue in Barrie?" where column G is the line revenue and column C is city.
- Add more criteria pairs for questions like revenue by city and segment.

## Order count for a segment: COUNTIFS
`=COUNTIFS(Orders!$D:$D, "Consumer")`
- Use when: counting orders for one customer segment (column D), or combining criteria such as segment and city.

## Average order value: AVERAGEIFS
`=AVERAGEIFS(Orders!$G:$G, Orders!$D:$D, "Consumer")`
- Use when: comparing average order value between customer segments.
- Check the count behind the average with COUNTIFS so a segment with very few orders is not over-interpreted.

## Check a date is a real date
`=ISNUMBER(B2)`
- Use when: verifying an order_date cell is stored as a real Excel date (a number) and not as text.
- Real dates can be formatted yyyy-mm-dd and grouped by month; text dates cannot.

## Flag possible duplicate Order IDs
`=COUNTIF($A:$A, A2)`
- Use when: checking duplicates by Order ID before using Remove Duplicates.
- Rows that look alike but have unique Order IDs are separate orders and must be kept.
