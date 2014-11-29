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

Internally, moneyguru might keep some mapping of the originally imported names.

| Original Name                  | Mapped to Account Name |
| -------------------------------|------------------------|
| GBF Market Foods UIXXXCDE ** 3 | groceries              |
| ACME ** 51332                  | groceries              |

Next time, when the user did an import action, moneyguru would take this mapping and intelligently and automatically fill in the account name with the mapped account name.

This would probably work for the majority of cases, and would be a worthwhile feature to add as described.  But, for the sake of argument, let's say the nonsense garbage at the end of the name is dependent on the mood of the bank's data entry specialist:  1 is for happy, 2 for unhappy, and 3 for miserable.  Also, the first part is the time of day XOR'd with a sweet, custom Cesar cipher piped into a base64 compressed and truncated [random number](http://xkcd.com/221/).  Pretty soon, our table is blowing up:

| Original Name                  | Mapped to Account Name |
| -------------------------------|------------------------|
| GBF Market Foods UIXXXCDE ** 3 | groceries              |
| GBF Market Foods UIAASVXS ** 2 | groceries              |
| GBF Market Foods UIXADSXX ** 1 | groceries              |
| GBF Market Foods UIOJOJAA ** 3 | groceries              |
| ACME ** 51332                  | groceries              |

Each time, the user is typing in the mapped account name and saying to herself, "moneyguru is dumb."  Additionally, maybe there is something in that name that will indicate to the user that they should append a certain description to the transaction.  For instance, maybe GBF Market Foods only sells produce, so they want to mark "produce" in the description whereas ACME only sells "turkeys and dynamite".  Again, the user is typing this in by hand each time, muttering obscenities.

We'd like to avoid that impression, but we can't predict these subtleties.

## Feature: Import Rules

Enter an intelligent import autofill feature implemented through "Import Rules".  These will have a user interface inspired by [Outlook's e-mail management rules](https://support.office.com/en-ca/article/Manage-email-messages-by-using-rules-50307363-0e79-4f6a-95c0-04b922a2ff13) or the [if-this-then-that](https://ifttt.com/wtf) style.

So, now internal data table will start to expand a little bit, being the placeholder information for the following sentence: "If [Import Column's Row Information] [Is/Is Not] [Conditional] [Conditional Value], Then [Target Column of the Current Row] [Action] [Action Value]."

Let's give a simple example before diving into each placeholder individually.

| Column      | Is/Is Not | Conditional | Value         | Target   | Action | Value     |
|-------------|-----------|-------------|---------------|----------|--------|-----------|
| Description | Is        | Equal To    | ACME ** 51332 | Transfer | Set To | groceries |

That's what changing the import table manually will result in, that entry being added to our placeholder's table.  So let's take a look at what some of these placeholder table columns represent.

* "Column" the name of the column being imported for each row.  It's value is the associated row's value.
* "Is/Is Not" [is... well... is?](http://www.youtube.com/watch?v=4u2ZsoYWwJA&t=7m0s)
* "Conditional" is the type of logical boolean test that is performed given the next value.
* "Value" is the parameter value for the conditional.
* "Target" is the target column for the row after the rule has been processed.
* "Action" is what to do to that column, for that row, using the next value if the conditional was satified.
* "Value" is the parameter value for the Action.

Most of these are self-explanatory, but we want to fully enumerate possibilities for "Conditional" and "Action".  For "Conditional", the proposed values are

* Equal To
* Contains
* Matches (Regular Expression)

For "Action", the only value we might start off with is "Set To".  Other actions might be interesting, such as "Combine"/"Merge", which perhaps takes two or more columns the user designates to be merged.  See, for example [the csv loader's mergeable fields](../../tree/master/core/loader/csv.py#L44).  This would mean that there might be more than one value that would need to be presented to the user for selection.  This might be an interesting target for a later iteration on this feature.

The user would be provided an interface (see UI section) for administering these rules:

* Add a new group of rules (edit, rename, and delete)
* Add a rule to a group (edit, rename, and delete)
* Change the precedence (evaluation order) of a rule.
* (Possible? Later iteration...) Choose whether the rule is enabled/disabled?
* (Possible? Later iteration...) Choose whether the rule stops evaluation sequence of later rules when the condition is satisfied?

Another interesting possibility for a later iteration is conjunction / disjunction.  Let's say we had two rules...

| Column      | Is/Is Not | Conditional | Value         | Target      | Action | Value           |
|-------------|-----------|-------------|---------------|-------------|--------|-----------------|
| Description | Is        | Equal To    | ACME ** 51332 | Transfer    | Set To | groceries       |
| Description | Is        | Equal To    | ACME ** 51332 | Description | Set To | food & dynamite |

Everything up to the target column is the same, so it might be interesting to provide an "And" for Actions / Conditionals.

This would suggest that perhaps our conditionals and our actions should be separate.  This might allow the user to select or apply an action regardless of the conditional, or change the conditional without affecting the action.

## Implementation

There is a user experience, data flow, and logical component design.  We'll first examine the closest matching existing feature set.

### Existing Features

_User Experience_: Currently, the import window of MoneyGuru has a small section to the import window labeled, "Are some fields wrong?  Fix them!"  This comes with a small checkbox which allows the change to be applied to all accounts, which will apply the action to all open tabs and every row inside those tabs.

The selectable changes include date format changes, switching the description and payee fields, and inverting the amount field.  These are really the action part of our import rules in the absence of conditionals.  

This does match a little of our conditionals, however, in that the date fields are checked to ensure that left portion of the date field matches before allowing the rule to be applied.  For example, using a two digit year on the date field will not allow any of the date actions to be applied.  In addition, the actions also appear to be post-parsing.  You can see that any action can be applied twice, so our invert amounts can be applied twice to get the original result.  

For the date actions, let's say we are importing a date field "02/03/2010".  This enables the "Fix" button, and pressing visually changes the "02/03/10" to "10/02/03".  Pressing again changes it back to the original representation, which would indicate that the data structure with parsed year was being used rather than the string being manipulated (otherwise it would no longer match and the rule could not be applied).

_Logical Design_: Most of the code which provides this feature set is provided directly in the `core.gui.import_window.ImportWindow` class and its associated functions: `_swap_*` where `*` indicates the various actions that are available.  These actions are coded into the `ImportWindow` class, where just prior to showing the window, the list of available actions is refreshed.

_Sequence and Data Flow_: When the user presses "Import...", the application allows the user to pick a path.  That path is presented to a sequence of loaders which try to read the file: native XML, ofx, qif, and csv. See `core.gui.main_window.MainWindow.parse_file_for_import`.  After this, we end up getting to the `core.gui.import_window.ImportWindow` through `core.gui.main_window.MainWindow.load_parsed_file_for_import`.  If we load a CSV file, we'll take a small interlude through the `core.gui.csv_options.CSVOptions` class which provides some layout options for the file.  However, we still end up back at `load_parsed_file_for_import` via the `CSVOptions.continue_import` function.

At this point, the user has the ability to click the button labelled "Fix", which is named `swapButton` in most of the UI controller code.  UI controller code for this button interacts with the controller code via two functions, `can_perform_swap` and `perform_swap`.  

These functions operate on `core.gui.import_window.AccountPane` objects which wrap accounts loaded ... (more)