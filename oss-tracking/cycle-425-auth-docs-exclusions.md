# Cycle 425 — authentication documentation screening

## Supabase #54647 (Python)
- https://github.com/supabase/supabase/issues/54647
- Competing open PRs identified in cycle 424: https://github.com/supabase/supabase/pull/54648 and https://github.com/supabase/supabase/pull/54649. Both directly address the issue, including matching response IDs. Their native validation is author-reported, not independently reproduced.
- Decision: exclude to avoid duplicate work.

## JavaScript getUserById example
- Source: https://github.com/supabase/supabase-js/blob/master/packages/core/auth-js/src/GoTrueAdminApi.ts#L577 (retrieved blob 49b9ac00fcf71ae182afcd52008e1495c694f1ab).
- Documentation YAML references this SDK method; the example is actually in the SDK TSDoc. It passes an integer despite the method's string signature and validateUUID(uid) call. Sample user identifiers also use 1.
- Competing open PR freshly confirmed: https://github.com/supabase/supabase-js/pull/2856 (explicitly includes getUserById documentation correction).
- Decision: exclude to avoid duplicate work. No native tests run or production changes made.
