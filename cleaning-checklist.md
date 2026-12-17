# Data Cleaning Checklist

Portfolio project by Simant Dhakal (December 2026). Step-by-step checklist used on synthetic sales data.

## Before starting
- [ ] Save the raw file unchanged and work on a copy (for example, a "cleaning" sheet or workbook).
- [ ] Note the row count and column names so changes can be checked later.
- [ ] Confirm what each column means and which column is the unique ID (Order ID).

## Duplicates
- [ ] Check for duplicate Order IDs with COUNTIF before deleting anything.
- [ ] Use Remove Duplicates only on true duplicate rows.
- [ ] Keep look-alike rows that have unique Order IDs — they are separate orders.
- [ ] Record how many rows were removed and why.

## Text cleaning
- [ ] Apply TRIM to remove extra spaces from names and cities.
- [ ] Apply PROPER so city names use consistent capitalization.
- [ ] Use Paste Special > Values to lock in cleaned text.
- [ ] Check for blank or "Not found" values and investigate them instead of ignoring them.

## Dates
- [ ] Convert text dates to real dates with Text to Columns when needed.
- [ ] Format dates as yyyy-mm-dd.
- [ ] Verify dates are real dates with ISNUMBER, not text.
- [ ] Sort by date to spot impossible or out-of-range dates.

## Lookups and checks
- [ ] Add product names with XLOOKUP (or INDEX+MATCH), wrapped in IFNA with "Not found".
- [ ] Filter for "Not found" and fix missing product IDs at the source where possible.
- [ ] Cross-check totals with SUMIFS / COUNTIFS / AVERAGEIFS against a pivot-style summary.

## Final checks
- [ ] Row count reconciles with the raw data minus documented removals.
- [ ] No blank IDs, negative quantities, or invalid prices remain unflagged.
- [ ] Cleaned sheet is clearly named and the raw sheet is untouched.
