# dfin.pro portfolio import format

The dfin.pro portfolio upload reads a holdings CSV covering one or more accounts. Each row is one position an account held on the report date. The upload checks every row before it saves anything, and it imports the report only when every row passes, so a file built to these rules goes through in one pass.

## Columns

Write the header row with exactly these names, in this order. Include every column, and leave a value blank when a rule below says it may be blank. The only exception is `broker` and `account`: leave both columns out when the report does not identify its accounts, as the account rules below describe.

| Column | Required | Value |
| --- | --- | --- |
| `broker` | No | The broker's name, such as `RBC Direct Investing`. Picks between accounts that share an ending; blank means any broker. |
| `account` | Yes, unless both account columns are left out | Last 4 letters or digits of the account number, such as `4X7Q`. Never the whole number. |
| `date` | Yes | Report date, as `YYYY-MM-DD`. Use the same date on every row. |
| `ticker` | Yes | DFin ticker in `TICKER.EXCHANGE` form, such as `MSFT.US` or `SOXX.US`. Stocks and ETFs only. |
| `quantity` | Yes | Position size in shares. Positive for a long position, negative for a short one, never zero. Fractional shares are fine. |
| `average_cost` | Yes | Average cost per share in the trade currency, zero or more, including purchase costs. |
| `currency` | No | ISO code of the currency the average cost is in, such as `USD`, `CAD` or `GBp`. Blank means the account's base currency. |
| `book_cost_account_currency` | No | Total cost of the position in the account's base currency, zero or more. Blank when the report does not give it. |
| `memo` | No | Short label for the position, at most 200 characters. |

## Value rules

- Numbers use a dot as the decimal mark and carry no thousands separators, currency symbols, brackets or percent signs.
- The sign of `quantity` is the only thing that marks a short position. Write it with a leading minus sign, even when the broker prints shorts in brackets or in a separate column.
- Costs are never negative. A short position's average cost and book cost are positive.
- Every ticker contains exactly one dot, followed by the exchange. Take the ticker from `search_securities` rather than reshaping the broker's symbol.
- UK shares are always written in pence, with the currency `GBp`. When the report gives a UK share's average cost in pounds, multiply it by 100; when it already gives pence, use the figure as it is. Confirm with the user which unit the report uses whenever the column does not say. The book cost stays in the account's base currency.
- Other prices quoted in minor units keep the broker's unit code: `ILA` for agorot, `ZAc` for South African cents.

## Account rules

- dfin.pro matches a row to an account by the last 4 letters or digits of the account number, ignoring spaces, hyphens and case. Each account in dfin.pro stores only its own last 4 characters, so the user must enter them on each account before uploading.
- Every row needs an `account` value when the column is present. A row that matches no account, or several, is rejected.
- Fill `broker` whenever the report names the broker. It tells apart two accounts with the same ending, compared ignoring spacing, punctuation and case. When the name differs from the broker the account sits under in dfin.pro, such as `RBC` against `RBC Direct Investing`, the preview shows a warning and the user can still import.
- Without the two columns, the file is uploaded into one account the user chooses on the page, so it must hold only that account's positions. When the user chooses an account and the file does have the columns, every row goes into that account, and the preview warns about any row whose account number or broker names a different account.

## Position rules

- Each security appears once per account. When the report shows several lines for one security in one account, such as separate lots, combine them into one row with the total quantity and the quantity-weighted average cost. The upload refuses a file that lists a ticker twice for the same account.
- `average_cost` is the average cost per share in the security's trade currency.
  - When the report gives only a total cost in the trade currency, divide it by the quantity.
  - When it gives no cost at all, ask the user for one. Do not use the market price instead without the user's approval, because that sets every gain to zero.
  - Market value, unrealized gain and percent-of-portfolio columns are not imported. Use them only to check that cost, quantity and currency agree.
- `book_cost_account_currency` is the position's cost in the account's base currency.
  - For a position in another currency, dfin.pro divides the book cost by quantity times average cost to get the exchange rate the position was bought at. Fill it only from the report, and confirm with the user which currency the report's book cost column is in.
  - For a position in the account's own currency, the book cost must equal quantity times average cost, allowing for rounding. A mismatch rejects the row, so check that both columns describe the same thing.
  - Leave it blank when the report does not give it. dfin.pro then uses the market exchange rate for the date.
- Closed positions, with a quantity of zero, are left out.
- `memo` may say where the position came from, for example `From <broker> holdings report`.

## Repeat uploads

- A holdings report describes each of its accounts on its date. Uploading a newer report replaces the positions loaded from earlier reports for every account the new report covers. Accounts it does not cover keep their positions.
- Trades the user entered by hand or loaded from a trade file stay as they are. If the account already has such trades for the same securities, the preview warns that the shares would be counted twice; the user decides which to keep.
- Uploading the same report again replaces it with itself, so it is safe.

## Checklist

Before reporting back, confirm that:

- The header row matches the column list exactly.
- Every row has the report date in `YYYY-MM-DD` form, a non-zero quantity and an average cost of zero or more.
- Every ticker came from `search_securities`, or the row is marked `UNRESOLVED` and listed.
- Every row has an `account` value of at most 4 letters or digits, or the file leaves out both account columns and holds one account only.
- Each security appears once per account.
- Line counts add up: positions written plus lines left out equals the position lines in the source, counting combined lots once.
- Every UK share has the currency `GBp`, with its average cost in pence.
- For each position in the account's currency whose report gives a book cost, quantity times average cost matches it, allowing for rounding.

## Upload

The skill offers to import the file through DFin and only mentions that a manual import is possible. Give these steps only when the user asks how to import the file themselves:

1. **Fix the open items.** Replace each `UNRESOLVED` ticker, or delete its row. The upload refuses the whole report while any row is invalid.
2. **Save the CSV.**
   - In Excel, select the import sheet, then choose File, then Save a Copy (or Save As), and pick `CSV UTF-8 (Comma delimited)`. Excel saves only the selected sheet, so repeat this for each account's sheet.
   - Where the system's list separator is a semicolon, check that the saved file uses commas.
3. **Set up the accounts.** On dfin.pro, open Portfolios, then the Brokers and accounts tab. Add the broker if it is not there yet, then add each account the file names under it, with the last 4 characters of its account number. The import never creates brokers or accounts.
4. **Preview the upload.** On the Import tab, choose where the file goes and the file itself.
   - When the file has `broker` and `account` columns for one broker's accounts, choose All accounts at that broker.
   - When it covers accounts at more than one broker, choose Accounts named in the file.
   - Otherwise choose the account the file is for.

   Then select Preview. The preview lists any rejected rows by row number, and for each account how many positions it gets and how many earlier report positions it replaces.
5. **Import.** Select Import to save the positions.

When the user accepts the import through DFin, follow step 10 of the skill: one `import_portfolio_holdings` call per account, without the `broker` and `account` columns. The tool applies the same rules: every row must pass, and the report replaces the account's earlier report.
