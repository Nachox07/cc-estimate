# Usage trial

The backtests say how accurate the ranges are. They don't say whether an estimate changes what anyone
does. This trial answers that, and new features wait for it.

**Scope:** the next 20 real tasks in a row that are about to be planned, no skipping. It ends at 20 tasks
or on 2027-02-28, whichever comes first.

**Before running `estimate`**, write a row in `data/trial.csv` (git-ignored, so it stays private):

| column | what goes in it |
|---|---|
| `date`, `task` | the day and the issue or ticket |
| `my_range_days` | your own 80% range |
| `my_decision` | what you would do now: the scope, the order or the date you would promise |

**Then** run `cc-estimate estimate --size <S> --issue <N> --log`, and fill in:

| column | what goes in it |
|---|---|
| `tool_range_days` | the range it printed |
| `final_decision` | what you actually did |
| `changed` | `yes` only if the estimate changed the decision |
| `why` | one line |

**What decides it**

- No `yes` in the trial: archive the project.
- Fewer than 10 tasks by the end date: archive it too. Not reaching for the tool is an answer.
- At least one `yes`: read those rows, and build only what would have helped there.

Coverage from `score` is worth reading but doesn't decide anything: with 15 to 20 estimates it is only
accurate to about 10 points either way.

**Parked until then**

| PR | what would bring it back |
|---|---|
| [#21](https://github.com/Nachox07/cc-estimate/pull/21) split / merge advice | a trial row where the open question was whether to split the task |
| [#23](https://github.com/Nachox07/cc-estimate/pull/23) Jira source | someone with a real Jira who will run it |
| [#25](https://github.com/Nachox07/cc-estimate/pull/25) coding and review wait | a team repo with named reviewers where its `backtest` beats the baseline on the wait |
