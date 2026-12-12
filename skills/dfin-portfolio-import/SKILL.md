---
name: dfin-portfolio-import
description: >-
  Standardize a broker's holdings report into the dfin.pro portfolio import CSV. Use when the user wants to upload the positions, holdings or cash balances of a brokerage or custodian account into a dfin.pro portfolio, or asks to clean, map, convert, or reformat a broker holdings spreadsheet, CSV, or statement for that upload. Works in a spreadsheet such as Excel, where it builds the import sheet in the workbook, or with files, where it writes the CSV, and can import the result straight into a dfin.pro account. Holdings reports only; it does not convert trade or activity histories.
---

# dfin.pro Portfolio Import

DFin skill version: 0.2.0, updated 2026-12-11.

Brokers report holdings in their own layouts, with their own column names, symbols, sign conventions and cost conventions. A dfin.pro portfolio accepts a standard holdings CSV with one row per position and one `CASH` row for each currency of cash an account holds. One file can cover several accounts, each named by its broker and the last 4 characters of its account number, and a newer report for an account replaces the positions and cash of that account's earlier one. This skill turns a holdings report into that file without changing what the broker reported, and shows the user every assumption before the file is used.

Before the first DFin tool call in a task, read `agent_help(topic="agent_guide")` once if it has not already been read. The skill uses `search_securities` for ticker resolution, `list_portfolios` to find the dfin.pro account for each account in the report, and `import_portfolio_holdings` to check the finished report with a dry run and, once the user approves, to import it. Read `agent_help(topic="methodology_portfolio")` before the first portfolio tool call. If DFin tools are not connected, build the sheet anyway and mark every ticker you could not confirm, as step 5 describes.

Read [references/import-format.md](references/import-format.md) completely before mapping any data. It defines every column, the value rules the upload enforces, and how a newer report replaces an earlier one.

## Target layout

This is what a finished output looks like for two USD accounts at one broker, whose account numbers end in `4X7Q` and `0921`, holding U.S., Canadian and London shares and cash. The header row is always the same nine columns in this order, each position is one row, and each currency of cash is one row:

```csv
broker,account,date,ticker,quantity,average_cost,currency,book_cost_account_currency,memo
Example Securities,4X7Q,2026-11-28,MSFT.US,120,231.85,USD,27822,From broker holdings report
Example Securities,4X7Q,2026-11-28,RY.TO,200,118.40,CAD,17286.40,
Example Securities,4X7Q,2026-11-28,SHOP.TO,45.5,98.10,CAD,,Book cost not in report
Example Securities,4X7Q,2026-11-28,AZN.LSE,150,11240,GBp,21243.60,
Example Securities,4X7Q,2026-11-28,TSLA.US,-20,240,USD,4800,Short position
Example Securities,4X7Q,2026-11-28,UNRESOLVED,300,1450,GBp,,"Broker symbol ABC.L, ABC Holdings plc; no DFin match"
Example Securities,4X7Q,2026-11-28,CASH,15230.55,,USD,,
Example Securities,4X7Q,2026-11-28,CASH,2104.10,,CAD,,
Example Securities,0921,2026-11-28,MSFT.US,40,310.20,USD,12408,
Example Securities,0921,2026-11-28,CASH,-850,,USD,,Margin debit
```

- **Every row** names its account: `broker` is the broker's name and `account` is the last 4 characters of the account number, never the whole number. dfin.pro sends each row to the account in the portfolio with that ending, and uses the broker only to choose between accounts that share one.
- **Row 1** is in the account's own currency, so its book cost must equal quantity times average cost (120 × 231.85 = 27,822), allowing for rounding. Leaving `currency` blank would mean the same thing.
- **Row 2** is a Canadian position priced in CAD. Its book cost in USD lets dfin.pro work out the exchange rate the position was bought at.
- **Row 3** is also in CAD and has a fractional quantity. The report gave no USD book cost, so the column is blank and dfin.pro uses the market rate for the date.
- **Row 4** is a UK share listed in London. UK shares are always written in pence with the currency `GBp`, so an average cost of £112.40 becomes 11240. The USD book cost sets its exchange rate.
- **Row 5** is a short position, written as a negative quantity. It is in USD, so its book cost is checked like row 1.
- **Row 6** is a UK share in pence that could not be matched to a DFin ticker, so it is marked `UNRESOLVED` and the memo keeps the broker's symbol and name for the user. The memo is quoted because it contains a comma. The upload refuses the whole file until this row is fixed or deleted.
- **Rows 7 and 8** are the first account's cash. A `CASH` row puts the balance in `quantity` and its currency in `currency`, and leaves `average_cost` and `book_cost_account_currency` blank. Each currency is its own row.
- **Row 9** is in the second account. The same security may appear once in each account.
- **Row 10** is the second account's cash. A negative balance is money owed to the broker, such as a margin debit.
- Every row carries the report date. The upload treats the file as each account's holdings on that date.

## Workflow

1. **Find the source data.** Identify the sheet, range, file or pasted table that holds the broker data, and its header row. Leave the user's original data untouched; write the result to a new sheet or file.
2. **Confirm it is a holdings report.**
   - A holdings report lists positions held on one date: security, quantity, and usually average cost or book value and market value. Continue with step 3.
   - A trade, transaction or activity history lists dated buys, sells, dividends, deposits or transfers. This skill does not convert those. Tell the user, ask them for a holdings or positions report from the same broker, and stop. Single activity rows can be recorded one at a time with `record_portfolio_trade` when the user asks; follow `methodology_portfolio` for that.
   - If the data mixes both, use only the holdings section and say so.
3. **Identify the accounts.**
   - When the report shows account numbers, fill `broker` with the broker's name and `account` with the last 4 letters or digits of each row's account number. Keep every account in the one output. Never write a whole account number.
   - When it shows no account numbers, call `list_portfolios` and ask the user which of their dfin.pro accounts each section belongs to, offering the accounts at that broker by label and ending. Use the chosen account's `account_number_ending` as the `account` value. When the chosen account has no ending, or the user would rather not use it, leave out the `broker` and `account` columns and produce one output per account, named after it, and keep its `account_id` for step 9.
4. **Map the columns.** Match each broker column to a DFin column using the reference. Show the user the mapping as a short list (broker column to DFin column) before converting, and ask about any column whose meaning or currency is unclear. Do not guess units, currencies or signs from the size of the numbers.
5. **Resolve tickers.** Every ticker must be a DFin ticker in `TICKER.EXCHANGE` form, such as `MSFT.US`.
   - Look up each distinct broker symbol, together with the security name the report gives, with `search_securities`. Use the ticker the tool returns.
   - One symbol can be listed on several exchanges: `MSFT.US` is the U.S. share priced in USD, while `MSFT.TO` is a Canadian depositary receipt priced in CAD. Pick the listing from the exchange, market or currency the report shows for the position, not from the symbol alone.
   - Share-class symbols such as `BRK.B` or `BRK/B` must come from the lookup, because the upload reads the part after the only dot as the exchange.
   - When the lookup finds no match or several plausible matches, leave the row in the output, write `UNRESOLVED` in place of the ticker and list it for the user. Never pick between candidates or invent a suffix.
   - Cash and sweep balances that have no ticker become `CASH` rows, as step 6 describes. A money-market fund the lookup resolves to a ticker stays a position like any other fund.
   - Option, bond and other non-equity lines are not importable. Leave them out and list them.
6. **Convert the positions.** Follow the reference's position rules:
   - `average_cost` is the average cost per share in the security's trade currency. For UK shares that currency is `GBp`, pence: multiply a cost the report gives in pounds by 100.
   - `book_cost_account_currency` is the position's total cost in the account's base currency, when the report gives one.
   - The quantity keeps its sign: positive for a long position, negative for a short one.
   - Each security appears once per account. Combine lots and repeated lines of one account into one row before writing it.
   - The date is the report date, the same on every row. Confirm it with the user when the report does not print it.
   - Write dates as `YYYY-MM-DD` text, so the spreadsheet cannot turn them back into a local date format when it saves.
   - Write the account's cash as one `CASH` row per currency, following the reference's cash rules: the balance in `quantity`, negative when the account owes the broker, its currency in `currency`, and `average_cost` and `book_cost_account_currency` blank. Add together the cash and sweep lines in one currency of one account. Leave out a currency whose balance is zero.
   - When the report shows no cash for an account, ask the user whether it holds none or the report leaves it out. Importing a report without `CASH` rows removes the cash an earlier report gave that account.
7. **Build the output.**
   - In a spreadsheet, create a sheet named `DFin import` (or `DFin import - <account>` for each account when the account columns are left out). Put the header row in row 1 in the reference's column order, with one position per row below it. Format the date column as text and keep numbers free of thousands separators and currency symbols.
   - With files, write a UTF-8 CSV with a comma separator and the same header row.
8. **Check the result.** Run every check in the reference's checklist and fix what you can from the source data. What cannot be fixed stays visible: the row is kept with its problem, and the problem is listed for the user.
9. **Match the accounts and check the import.** Do this before reporting, so the report states facts rather than asking the user to check. Both calls only read; neither saves anything. When DFin tools are not connected, skip to step 10.
   1. Call `list_portfolios`. For each account in the output, find the dfin.pro accounts whose `account_number_ending` equals its `account` value, ignoring case.
      - An output without account columns already has the `account_id` the user chose in step 3.
      - One account matches: use its `account_id`. Do not ask the user to confirm it.
      - Several match: keep the ones whose broker matches the report's broker. If more than one remains, list them for the user in step 10 and ask which to use.
      - None matches: look for an account at the same broker with a blank `account_number_ending`. Name it in step 10 as the likely account, but do not use it until the user confirms it and adds the ending on dfin.pro, then call `list_portfolios` again. When there is no such account, the account must be added on dfin.pro first.
   2. For each matched account with no open problems, call `import_portfolio_holdings` with its `account_id`, its rows without the `broker` and `account` columns, and `dry_run` set to true.
      - Row errors mean the import would fail. Fix what you can from the source data and run the dry run again; list the rest as open problems.
      - Keep the counts of positions and cash lines it would replace, and every warning, for the report.
10. **Report back.**
    - Give the number of positions and cash rows written per account, and the lines left out grouped by reason.
    - List the unresolved tickers and every assumption you made, such as a report date or a cost currency the user confirmed.
    - For each account, name the dfin.pro account it matched, such as "BMO 6485 → RRSP (CAD)", with what the dry run found: positions and cash lines it would replace, and each warning. Never tell the user to check that an account exists when `list_portfolios` has already answered it.
    - For an account that matched nothing, or more than one, say so plainly and ask the one question that resolves it, such as which account to use or whether to add the ending 6485 to the BMO RRSP account.
    - Say whether any problems remain. The upload imports a report only when every row is valid, so one bad row blocks the whole file.
    - Close by asking for approval to import, such as: "Everything checks out. Import these holdings into your dfin.pro accounts now? You can also upload the file yourself on dfin.pro." Do not give the manual upload steps unless the user asks for them; then follow the reference's upload section.
      - When some accounts are ready and others are not, offer to import the ready ones now.
      - When DFin tools are not connected, skip the offer, list the accounts the file names by broker and ending, and say the file is ready to upload on dfin.pro.
11. **Import, when the user approves.** Use the accounts matched in step 9 without looking them up again.
    1. For each approved account, call `import_portfolio_holdings` with its `account_id` and the same CSV text as its dry run.
       - If it returns row errors, nothing was saved for that account. Fix the listed rows, or ask the user, then run its dry run again and report before importing.
    2. Report the positions and cash lines imported and replaced per account, and every warning. A warning that the import removes cash means the account's earlier report had cash and this one has none; tell the user.

When the user later wants only to correct an account's cash, not import a new report, record it with `record_portfolio_trade` using `cash_adjustment` and `set_balance`, as `methodology_portfolio` describes.
