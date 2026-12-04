# quicopt 0.9.1

* `DEFAULT_BASE_URL`, where `solve()` and `submit()` send a model unless given another `base_url`, is now `https://api.quicopt.com`, Quicopt's own address for the service. Versions 0.8.0 to 0.9.0 reached the same service at `https://quicoptapi.pgi.fz-juelich.de`. Your key works at both addresses, and the results are the same. The former address keeps working, so code that passes it as `base_url` runs unchanged.

# quicopt 0.9.0

* Breaking: `n =` and `scenarios =`, the argument names that 0.7.0 replaced, are no longer accepted. Write `length =` instead of `n =` in `num_var()`, `int_var()`, `bin_var()`, `add_var()`, `rand_var()` and `add_rand_var()`, and `n_scenarios =` instead of `scenarios =` in `evaluate()` and `resample()`. From 0.7.0 to 0.8.1 the former names worked with a warning, so a script that runs under 0.8.x without that warning runs unchanged. A script that still uses one now stops with an error: `evaluate()` and `resample()` say that the number of new scenarios is `n_scenarios`, before anything is sent, and a declaration such as `num_var(m, "x", n = 3)` says that a length is given as `length = 3`.

# quicopt 0.8.1

* `block()`, `set_start()`, `evaluate()` and `resample()` take much less time on a model with many variables. Each of them looks variables up by name, and that lookup took time growing with the square of the number of variables. On a model of 20,000 variables, each `block()` call took about 2 s, however few variables the block had, so 500 blocks of 40 variables took 15 minutes; they now take 0.3 s. Setting the start values from a result of 20,000 values took 6 s and now takes a few milliseconds, and `evaluate()` and `resample()` prepare their request in 0.2 s instead of 3 s. Results and error messages are unchanged.

# quicopt 0.8.0

* `DEFAULT_BASE_URL`, where `solve()` and `submit()` send a model unless given another `base_url`, is now `https://quicoptapi.pgi.fz-juelich.de`. The service there issues keys to registered users only: register at https://quicopt.com/signup/ and the key arrives by email. A call without a key is refused with a message that links to the sign-up page.
* When no `api_key` is passed, `solve()`, `submit()`, `evaluate()` and `resample()` read the key from the environment variable `QUICOPT_API_KEY`. Set it in your `.Renviron` file, and no script needs to carry the key.

# quicopt 0.7.0

* The help for `time_limit` no longer says that a search runs for all of it. The service may end a search sooner, once it stops finding better answers; `time_limit` is the most the search may take.
* Counts are named for what they count. The number of items of a permutation or a partition is `n_items` (`perm_var(m, "tour", n_items)`, `part_var(m, "teams", n_items, n_parts)`), the number of parts `n_parts`, and the number of scenarios `n_scenarios` (`set_scenarios(m, n_scenarios, seed)`, and `n_scenarios =` in `evaluate()` and `resample()`). The handles read the counts back as `$n_items` and `$n_parts`. Calls that pass the counts by position work as before; `perm_var(m, "tour", n = 5)`, `part_var(m, "teams", 6, parts = 2)` and `$n` or `$parts` on a handle need the new names.
* The length of a vector variable is `length`, as in `numeric(length = 3)`: `bin_var(m, "take", length = 6)` declares six yes-or-no decisions. The same holds for `num_var()`, `int_var()`, `add_var()`, `rand_var()` and `add_rand_var()`.
* The former names, `n =` for the length and `scenarios =` in `evaluate()` and `resample()`, still work, with a warning, and will stop working in a later release. Giving a former name together with its new one is an error.
* Sending a model is faster when it uses one expression in many places, such as a stock carried from month to month and costed in every month. R holds such an expression once, however often it is used, and `encode()`, which `solve()` and `submit()` call, now turns it into bytes once and repeats those bytes at every use instead of encoding it again each time. A planning model with 82 stocks over 20 months took 26.6 s to encode and now takes 1.4 s. The bytes are the same as before. The speedup needs R 4.2 or later; on R 4.1, encoding works as before.

# quicopt 0.6.1

* `max()`, `min()`, `sum()` and `prod()` accept a plain number before an expression. `max(0, demand - stock)` used to stop with "invalid 'type' (list) of argument", because base R chooses the method of these functions by their first argument only; only `max(demand - stock, 0)` worked. quicopt now provides its own versions of the four functions, which pass any call without an expression to base R unchanged. R notes them as masked from `base` when the package is attached.

# quicopt 0.6.0

* `num_var()` and `int_var()` take `semi = TRUE` for a variable that is either 0 or between its bounds, never in between: a delivery of nothing or of 10 to 25 units. Its bounds must be finite. `active(x)` is 1 when such a variable is not 0, so a fee per delivery is `fee * active(delivery)`, and a model that is otherwise linear is still solved to a proven optimum.
* `block(m, name, vars)` names the variables of one subproblem, such as one customer's deliveries. Every solution the service returns satisfies the constraints over one block's variables alone. A variable is in at most one block and needs finite bounds.
* `part_var(m, "teams", n, parts)` declares a partition: each of `n` items in one of `parts` parts. `part_of(item, P)` is an item's part and `size_of(part, P)` the number of items in a part, both vectorized over their first argument. A solution reports both under `res$structures$<name>`, and `set_start()`, `evaluate()` and `resample()` carry the division along.
* A model with `max()`, `min()`, `holds()` or a switch is solved by a search; such a model whose variables are all integer or binary needs finite bounds on each, as before, but one with a continuous variable is now accepted.
* `partition_decl()`, the constants `SEMICONTINUOUS` and `SEMIINTEGER`, and `program(blocks = )` are the data-layer forms. The service must be recent enough to know these constructs; an older one refuses the model when it is sent.

# quicopt 0.5.0

* `solve()` and `submit()` take `time_limit`, the number of seconds the solve may run, in place of the time the service would choose. A solver that proves its answer sooner still stops sooner; a search runs for all of it. The service grants at most its maximum, and a warning says so when it granted less; `res$solver_data$time_budget_s` is the time it granted. `solve()` waits for the answer at least `time_limit` plus a minute, and `job_result()` polls that long by default. The service must be recent enough to know the setting; an older one refuses the request.

# quicopt 0.4.0

* `perm_var(m, "tour", n)` declares a permutation: `n` items in `n` slots, one each. `item_at(slot, P)` is the item in a slot and `slot_of(item, P)` the slot of an item, integer expressions vectorized over their first argument; `precede(P, a, b)` requires item `a` in an earlier slot than item `b`. A solution reports both views under `res$structures$<name>`, and `set_start()`, `evaluate()` and `resample()` carry the order along with the plain variables.
* `lookup_table(m, "dist", values)` declares a numeric vector or matrix whose entries are read at positions the solver decides: `dist[item_at(1:4, tour), item_at(2:5, tour)]` is the legs of a round, `cost[choice]` a cost chosen through an integer variable. A lookup is an ordinary expression, and is random exactly when one of its positions is.
* A model with a permutation or a lookup is solved by search, as a model under uncertainty is, and the two combine. The service must be recent enough to know these constructs; an older one refuses the model when it is sent.
* `permutation_decl()`, `ir_struct_ref()` and `ir_table_ref()` are the data-layer forms, and `program()` takes `structures`.

# quicopt 0.3.0

* `uniform(min, max)`, `exponential(rate)` and `bernoulli(prob)` join `normal()` as named distributions, parameterized like `runif()`, `rexp()` and `rbinom(n, 1, prob)`. As with `normal()`, a parameter may be an expression, so a rate or a failure probability can depend on a decision. A numeric parameter outside its range is refused where the distribution is built.
* `variance(x)` and `std_dev(x)` measure how much a quantity varies over the scenarios. By default the scenarios are the whole distribution, so `variance(x)` is `expectation(x^2) - expectation(x)^2`; `sample = TRUE` divides by `n - 1` as `var()` and `sd()` do.
* `scenario_max(x)` and `scenario_min(x)` are the largest and the smallest value over the scenarios, and `scenario_quantile(x, prob)` is the value that the share `prob` of scenarios stays at or below (`quantile(type = 1)` of the scenario values). Minimizing `scenario_max(cost)` optimizes the worst scenario of the sample.

# quicopt 0.2.0

The release for checking a solution, not only finding one.

* `resample(m, res, seed)` evaluates a solution on scenarios it was not
  optimized for, and reports the out-of-sample objective and whether every
  constraint still holds. `evaluate(m, res, expr)` gives the value of any
  non-random expression at a solution, on the model's scenarios or, with
  `seed`, on fresh ones.
* `add(m, prob(...) >= level, margin = k)` tightens a chance constraint's level
  by `k` standard errors of the scenario estimate, so the level is cleared out
  of sample rather than merely in sample.
* `holds(a <= b)` is a comparison as a 0/1 expression, in each scenario; all six
  comparisons are allowed there, with an optional tolerance.
* `add(m, rel, when = b)` imposes a row only where the binary `b` is 1.
* `set_start(m, res)` warm-starts the next solve from a previous solution;
  `bin_var()` takes a `start` too.
* `rand_var(m, "weight", normal(c(6, 5, 4), 1))` declares a vector random
  variable, one independent draw per element.
* `is_random(x)` says whether an expression still varies across scenarios. An
  aggregator applied to a non-random expression, and a random objective or
  constraint, are now refused in R with the public names, before the service
  refuses them with wire names.
* `mean()` of a model expression is the mean over its elements, like `sum()`;
  `c()` concatenates expressions.

Fixed:

* `-x` and `prod()` over three or more elements encoded shapes the service
  rejected.
* `x <= 3` with a vector `x` added one row instead of one per element.
* The `solution` of a result is ordered as the variables were declared. It
  used to keep the order the answer arrived in, which is the service's own,
  so `which(res$solution == 1)` did not count items the way the model did.

# quicopt 0.1.1

Documentation: every help topic with a usage section now states its value.

# quicopt 0.1.0

First release.
