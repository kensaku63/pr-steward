# Typed JSON reads and comparison boundaries

Use when an opt-in historical comparison adds corruption handling to an existing typed DB reader, Rust and JavaScript disagree on JSON equality or text boundaries, or a retained request needs rejection classification before editing can resume.

## Preserve the ordinary reader

`Json<T>` decodes directly into T. Replacing it with `Json<Value>` followed by `from_value` creates an intermediate tree and another traversal for every caller. Verify callers and the decoder in the pinned dependency before claiming a performance effect; the extra work is a code fact, while end-to-end latency remains unmeasured without a measurement.

A small boundary can keep one SELECT and the existing derived FromRow: fetch the raw row, decode it once into the typed row, and map only the intended column decode errors for the opt-in caller. SQLx 0.9.0 reports named ColumnDecode indexes in Debug form, including quotes such as `"definition"`. Verify the pinned implementation, exercise actual malformed values through DB/HTTP, and separately test that other columns, SQL and connection errors preserve their existing errors. Drop the raw row after decode rather than retaining its buffer across later awaits.

If serde defaults erase whether a field was present, retain the original persisted-presence predicate at its existing authority. An empty decoded value is not proof that legacy repair is required. A comparison-only SQL CASE can return a scalar flag without adding another JSON scan to the normal path; inspect both CASE evaluation paths and the query payload, rather than inferring cost from the flag alone.

## Validate historical containers at their authority

Prefer the existing container validator over a second path/size validator. Preserve the original file vector for response order and content bytes; a temporary validated container may sort internally. Reuse the same container for existing legacy derivation, and keep modern history free of current-schema recompilation or latest-version substitution.

Postgres jsonb rejects U+0000. A NUL test that cannot be persisted does not establish HTTP behavior: exercise the production validation helper in a unit test and use persistable invalid paths and exact capacity violations for DB/HTTP rejection. Keep these evidence scopes distinct.

## Keep numeric equality scoped

JSON has one number type, but serde_json distinguishes integer and float representations while JavaScript does not. If the approved comparison treats `1` and `1.0` as equal, use that rule consistently for both overall equality and changed entries. Preserve option presence, JSON types, array order, object key membership, and original left/right values.

Keep integer-to-integer equality exact. For mixed integer/float comparisons, check finite/integral values and the integer range before casting. The rounded upper endpoints 2^63 and 2^64 must be excluded; converting all numbers to f64 can collapse distinct integers. Test signed/unsigned boundaries, symmetry, negative/exponent representations, and source-bytes-changed/resolved-unchanged in shared fixtures. This local repair does not solve JavaScript's general large-integer precision or authorize a new wire/parser contract.

## Release retained requests only with admission evidence

A 4xx response alone does not prove that a saved request was never accepted. Before allowing correction with a new nonce, require both the server's structured rejection and an invalid condition in the exact saved input that the actual admission path rejects before receipt creation or replay. Keep the allowlist finite and code-backed. Authentication loss, conflict, unknown/non-JSON errors, network failure and otherwise valid requests must retain the complete JSON, original destination and nonce. Inspect Rust ApiError's root before converting it to a CLI error. Remove only the matching saved intent/file, preserve editable input and preparation, and require full confirmation before sending a corrected request. Do not introduce receipt queries, cancellation state or generic exactly-once mechanisms merely to classify a known input error.

Rust `str::trim` uses Unicode White_Space; JavaScript `trim()` differs at U+0085 and U+FEFF. A client-side proof must match the server's whitespace rule and count UTF-8 bytes, rather than UTF-16 string length or a broader trim. Test both differing code points, exact byte limits and multibyte text. Separately verify through the real HTTP/DB admission path that invalid input creates no receipt, while correction and exact replay create only one. Preserve null, empty and omitted JSON fields during unknown-outcome replay; validators must not silently normalize the saved request.

## Check both directions during a mixed-version rollout

Capture the JSON each client sends for an existing operation and decode it with the previous server's request type. A strict decoder can reject a newly added key even when its value is the default or an empty array. Test the original payload against the new decoder too. Include a non-default revision and nonempty content as controls. Omit a default only when absence has the same meaning. Preserve the nonce and every applicable precondition. Never strip fields and retry a rejected write.

Separately feed new states and event variants to the previous readers. Check whether an older writer can bypass new revision checks. Record which combinations were tested with decoders and which used real HTTP handlers. Passing request tests alone leaves reader readiness and writer cutover unverified.
