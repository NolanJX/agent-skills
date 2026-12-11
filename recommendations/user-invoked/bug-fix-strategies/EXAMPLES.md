# Examples

1. *Business logic*: **Order totals are off by a cent at reconciliation**
   - **Bug class**: Money is a decimal quantity, yet nothing stops it from being stored or computed in binary floating point, which can't represent most decimal fractions exactly.
   - **Redesign**: Introduce a money value type (integer cents, or a decimal paired with a currency) and make it the only way to store or compute amounts, so money can never be a float.
   - **Sweep**: Find every place that stores or computes amounts as floats and switch it to use exact decimal types or arithmetic (e.g., `DECIMAL` columns, `BigDecimal`).
   - **Patch**: Compute this one reconciliation total with exact decimal arithmetic.

2. *Frontend*: **The cart badge count disagrees with the cart page**
   - **Bug class**: The same state is duplicated across several components and kept in sync by hand.
   - **Redesign**: Keep each piece of shared state in a single source of truth that every component reads from, so there are no copies left to sync.
   - **Sweep**: Find every piece of state duplicated across components and broadcast a refresh event after every change.
   - **Patch**: Have the cart page tell the badge component to refresh after a quantity change.

3. *Performance*: **An order list issues 21 queries for 20 rows**
   - **Bug class**: ORM lazy loading makes a relation look like an in-memory property, even though accessing it before it's loaded silently issues a database query.
   - **Redesign**: Disable lazy loading. Accessing an unloaded relation throws instead of issuing a query, so relations must be loaded explicitly.
   - **Sweep**: Eager-load relations on every path that would otherwise issue one lazy-load query per row, and turn on N+1 detection in tests.
   - **Patch**: Add eager loading to this endpoint.

4. *Concurrency*: **A flash sale oversells stock**
   - **Bug class**: Resource APIs let callers check a value and update it in separate operations, so another request can change the value between the check and the update.
   - **Redesign**: Make the APIs for resources like stock and balances expose only atomic operations (e.g., "decrement if in stock"), so callers can no longer check and update in separate operations.
   - **Sweep**: Find every check-then-update sequence (e.g., stock, balances, coupon redemption counts) and replace it with a conditional update or guard it with optimistic locking.
   - **Patch**: Wrap this flash-sale endpoint in a distributed lock.

5. *Security*: **Changing the order ID in the URL shows someone else's order**
   - **Bug class**: ID lookups for user-owned records are unscoped by default, so each endpoint must enforce ownership itself.
   - **Redesign**: Deny cross-user access by default. The data access layer automatically scopes queries to the current user (e.g., via Hibernate filters or database row-level security), and accessing another user's data requires an explicit override.
   - **Sweep**: Find every endpoint that loads a user-owned record by ID, add an ownership check, and cover each with an automated access-control test.
   - **Patch**: Add an "order belongs to the current user" check to this endpoint.

6. *Operations*: **A production service connects to the test database**
   - **Bug class**: Environments can reach each other's resources, so a misconfigured service can connect to the wrong environment.
   - **Redesign**: Isolate environments. No network path, no shared credentials; a misconfigured service simply can't connect.
   - **Sweep**: Make every service verify at startup that each configured resource belongs to the service's environment, and refuse to start on a mismatch.
   - **Patch**: Correct this config value.

7. *AI integration*: **LLM output occasionally fails to parse as JSON**
   - **Bug class**: Callers that expect JSON receive unconstrained free-text output from the model, so valid JSON is likely but never guaranteed.
   - **Redesign**: Have the LLM client enforce structured output (constrained decoding) on every call that expects JSON, so generation itself can only produce valid JSON.
   - **Sweep**: At every call site that expects JSON, parse the model's output, and if parsing fails, retry or fall back, so no caller breaks on invalid JSON.
   - **Patch**: At this call site, repair common formatting errors (e.g., trailing commas, missing brackets) before parsing.
