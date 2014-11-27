#Import Rules (Intelligent Import Autofill)

This page will describe changes proposed for the intelligent import auto fill implemented through "import rules".  This feature was spurred by ticket [#26](../issues/26).

## Background

There is some manual effort involved when importing from different sources, especially those where the file format is not entirely standardized such as comma separated value files.  It is most likely that the predominant use case for imports are bank statements in the form of CSV files.

Most bank or credit card statements have transaction descriptions which indicate to the user which account are effected by that transaction.  For example, let's say we had the following two transactions in an account:

| Date    | Description                    | Credit | Debit   |
|---------|--------------------------------|--------|---------|
| 1/2/14  | GBF Market Foods UIXXXCDE ** 3 |        |  56.34  |
| 1/2/14  | ACME ** 51332                  |        |  34.23  |

So currently, the user may press the "Download as CSV", and imports this into money guru by labeling the date, description, credit and debit as date, account, increase, and decrease, respectively with the target account set to "Savings Bank #1" (or credit card, checking account, etc).

This would create two new accounts, "GBF Market Foods UIXXXCDE ** 3" and "ACME ** 51322", but the user says, "Oh, that's Market Foods and ACME which are part of my groceries account."  The first part of each gives the user a clear indication as to what account is at play, but the second part is just nonsense garbage.  The user either has to edit the CSV file before hand or after the import action, but it would be nice if this was part of the import action and a little more intuitive and automated.

Let's say we allowed the user to type into the import table new labels, so he changes the above to:

| Date    | Account                        | Increase | Decrease   |
|---------|--------------------------------|----------|------------|
| 1/2/14  | groceries                      |          |  56.34     |
| 1/2/14  | groceries                      |          |  34.23     |

Internally, moneyguru might keep some mapping of the originally imported names

| Original Name                  | Mapped to Account Name |
| -------------------------------|------------------------|
| GBF Market Foods UIXXXCDE ** 3 | groceries              |
| ACME ** 51332                  | groceries              |
