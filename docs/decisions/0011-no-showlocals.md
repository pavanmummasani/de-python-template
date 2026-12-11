# 0011: No `--showlocals` in generated pytest options

**Status:** Accepted (since 0.2.6)

**Context:** cookie adds `--showlocals` to pytest `addopts`, so a failing
test prints its local variables. Generated projects run integration tests
with real API keys and tokens, and their CI logs are public.

**Decision:** Generated `addopts` leave out `--showlocals`. Developers pass
`-l` on the command line when they need locals.

**Consequence:** CI failure output is shorter and cannot print secrets held
in locals. Local debugging needs one extra flag.
