# Validator and Deno compatibility lock refresh

The primary pnpm manifest and frozen graph already select spec-validator 0.2.2.
The retained Deno lock instead recorded the old 0.1.0 package and stale npm
manifest inputs. Native Deno lock generation now reflects the current declared
npm inputs and resolves the same 0.2.2 validator, without changing production
source, manifests, npm release intent or the operator boundary.

The first native generation was blocked by Deno's default 24-hour minimum age
for the newly published 0.2.2. After verifying the registry release, the explicit
local regeneration used `deno install --lock=deno.lock --frozen=false
--minimum-dependency-age=0`. The source age policy is unchanged. Deno reports
ignored fsevents lifecycle scripts under the existing nodeModulesDir none
policy; those scripts were not enabled.

`deno check --frozen --sloppy-imports src/index.ts src/client.ts` passes with
this lock. The first specification run passes validation, all 156 tests and
mdBook, then rejects the unmapped canonical update for the Deno lock. The owning
operator chapter now records the compatibility-lock boundary. After that update, all five specification lanes pass. Node audit/checks, all
156 tests, and the package build pass. Hosted final-head qualification remains
pending. The primary pnpm graph is unchanged.
