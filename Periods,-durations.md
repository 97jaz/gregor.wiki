## Design

- A `period` is a struct that maps date and time fields (e.g., `seconds`, `years`, etc.) to exact integers.
- A `period` implements `gen:dict`, so its field values can be extracted with `dict-ref`, set with `dict-set`, etc.
- A `period` can be "compacted" (via `compact-period`).
  - A compacted `period` can contain only years, months, days, seconds, and nanoseconds.
  - A compacted `period` will have no more than 11 months and no more than 999999999 nanoseconds (absolute value). It may have any number of years, days, and seconds.
  - Note 1: nanoseconds would be sufficient to represent all the time fields, but the number could be outrageously large, so we include seconds, too.
  - Note 2: we do not consider `days` a time field, since it obeys the rules of date arithmetic, not time arithmetic. That is: if we add N days to a `moment`, we're doing calendar-based arithmetic; we're not adding POSIX seconds.
- A `period` satisfies `date-period?` if *all* of its mapped fields are in `'(years months days)`.
- A `period` satisfies `time-period?` if *all* of its mapped fields are in `'(hours minutes seconds milliseconds microseconds nanoseconds)`.
- The LHS of date and time arithmetic functions can be a `period`.
  - This necessitates adding `gen:date-arithmetic-provider`, `gen:time-arithmetic-provider`, and `gen:datetime-arithmetic-provider`.
  - `gen:date-arithmetic-provider` gets an `add-date-period` method.
  - `gen:time-arithmetic-provider` gets an `add-time-period` method.
  - `gen:datetime-arithmetic-provider` gets an `add-period` method.
  - `period` implements all three provider interfaces
- `duration-between` becomes `period-between` and returns a `period`.
  - The user can still request the fields that will appear in the resultant `period` (which can limit the precision of the result).
  - By default, `period-between` will return a compacted period.

## Old notes

- ISO 8601 defines durations (and uses them to define intervals)
  - Makes the distinction between nominal durations and... non-nominal ones? ... where the former can't be given an exact value. E.g., "5 years" cannot be mapped to a determinate number of seconds unless you know *which* 5 years you're talking about.

- Joda makes a similar distinction between durations, which are determinate, and periods, which are not.
  - The API didn't seem so wonderful, which might be why it was radically simplified in JSR 310 (or by the time it became java.time), where a period *only* comprises years, months, and days, while a duration comprises seconds and nanoseconds.

- Neither fits my use-case, which is what the existing `duration-between` targets: being able to represent a *determinate* interval in terms of user-requested fields.

- However, indeterminate periods are useful too, mainly for aggregation prior to arithmetic.
  - Could also offer functions like `period->nanoseconds/approx` and `(period->nanoseconds starting-at-time)`. Not sure how useful those are.

- Looking at [Julia's time periods](https://github.com/JuliaLang/julia/blob/master/base/dates/periods.jl), which might be a better fit.
  - Simple periods, like "5 days"
  - Compound periods that comprise (and normalize, to some degree) simple ones.

- Normalization, however, is something that needs to be *controlled* in my use case. Not fine-grained control; we only need to be able to specify the simple period types that should be used. (Maybe this is more of a denormalization.)

- But we also need a single sign, which, in the general case, is impossible for an indeterminate period. E.g., Is a period of "1 month, -30 days" positive, negative, or zero?

- This suggests that indeterminate and determinate periods are really quite different.

- An indeterminate period is made determinate by "anchoring" it (Vincent's phrase) to a particular time (moment).

- `duration-between` actually supplies two anchors and delivers the determinate period.

- But this terminology of "determinate" and "indeterminate" periods is wrong, unless a determinate period actually contains its anchors.

- What I get back from `duration-between` is really just a period that's guaranteed to have a single meaningful sign and is described in terms of the user-requested fields.

- But you can't do that after the fact. You can't take an arbitrary period (whether or not the sign is ambiguous) and (de)normalize it in that fashion. You can't turn days into years (or vice versa) unless you know which days (or which years).

- So there is no function that takes a period and a set of fields and gives you a new period using those fields -- or at least no useful function. Fields can only be specified at construction.