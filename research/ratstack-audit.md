# Ratstack runtime audit: inherit the invocation boundary, not the host

For [Blacknest investigation #2](https://github.com/mesterM12/blacknest/issues/2). **Recommendation:** define the operation and its public failures once; compose implementations, policy and infrastructure on the server; deliberately select the operations each transport exposes. Do not equate “same handler” with “same authority” or “same wire response.” Replace Foldkit, not the contracts. Keep an executable sandbox out of the default application.

**Evidence level:** verified by reading the tracked implementation, manifests and test assertions in [joelhooks/rat-stack at ff964a94600e77b99c2613e50b398b1751b8937c][pin]. Tests cited below are specifications present in that checkout, **not** passing runs from this audit. No dependencies installed, framework implemented, service deployed or upstream code copied. Each Blacknest recommendation is a **candidate**, not a compatibility or security claim. The [inheritance matrix](ratstack-inheritance-matrix.md) records dispositions.

## What actually depends on what

These are dependency directions, not a proposal to recreate Ratstack's workspace. Its [workspace definition][workspace] covers `apps/*` and `packages/*`. The [lockfile importers][lock] distinguish application dependencies from development/build tooling.

| Consumer | Runtime edges that matter |
| --- | --- |
| [`capability`][cap-pkg] | Depends only on `effect` (4.1.4 in this manifest). Separate entry points for contract, implement, RPC group, RPC handlers, HTTP, toolkit, browser tools and sandbox; a small dependency list does not mean every entry point is browser-safe. |
| [`core`][core-pkg] | Depends on capability, Effect, platform-node, XState 6.0.0-beta.3 and `@xstate/effect` 1.0.0-beta.2. Holds both contract-only subpaths and live operations. Import the narrow contract subpath, not the root, on the client. These are upstream pins, not pins verified for Blacknest. |
| [`cli`][cli-composition] | Node host composes core operations with local/remote services; the [surface registry][surfaces] also consumes learn, capability and devtools. HTTP, stdio MCP and local commands have **different** lists. |
| [`site`][site-pkg] | Worker host consumes auth, capability, core, crash, database, events, flags, intake-live, learn, lore and subscriber-delivery. Its [content composition][site-caps] selects reader, learning, execute, feedback and join surfaces separately. It does **not** ship the CLI filesystem inspector in the content RPC backend. |
| [`web`][web-pkg] | Depends on site, auth, core, capability, devtools and motion as a workspace app; Foldkit/Vite SSR and browser artifacts have different imports. The manifest alone does not prove separation; inspect emitted code. |
| Storage, private auth, operators | [`auth`][auth-pkg] depends on database and capability; [`RunLog`][runlog] adapts validated inputs to a [repository port][store], not vice versa. A separate [`catalog` package][catalog-pkg] defines an [Alchemy Domain operator API][operator-api]; a [host middleware][operator-token] supplies operator identity. It is not another projection of `defineContract`. [`infra`][infra-pkg] composes site/catalog-server/turbo-cache; deployment is not a core operation dependency. |

A Blacknest contract package should contain portable schemas and metadata; server implementations should depend on narrow ports, not Next, Hono, tRPC or an ORM. Put each host's registry and layer assembly at its entry point. Hono, tRPC and Next are **new adapters** in this design, not demonstrated by the audited projections.

## One operation, from input to the wire: `inspectFile`

1. **Contract:** [`inspectFileContract`][domain-contracts] names a struct with a string `path`, output stats and `FileStatsError`. Read-only/idempotent are descriptive. Nothing in this schema confines the path to a tenant or directory. [`defineContract`][contract] stores schemas, partial annotations (flags default false), an optional HTTP route and `needsApproval` (default false). Schema codecs need no encoding/decoding services. Annotated names of `:params` must belong to the input fields. The data contract has no handler, actor or authorization rule.
2. **Dispatch:** [`inspectFile`][inspect] pairs that contract with `runInspectMachine`. [`implement`][implement] expects **decoded** input and a typed Effect; it does not decode an arbitrary value or encode every return. It wraps execution in [`CallWatch`][watch] (pass-through unless supplied) and checks `Approval` before the operation when flagged. Untrusted callers, including direct server actions, need a real decoding boundary. Watching calls is not granting them authority.
3. **Services and state:** the [scoped actor][machine] invokes an Effect that requires [`FileInspector`][inspector]. Its layer acquires the platform filesystem, reads bytes and maps platform failure to `FileStatsError`; [pure stats and the failure class][stats] carry counts or a path/reason. The actor's terminal states distinguish inspected from unreadable and return the original `Cause` on the failure path. Joining a stopped/failed actor outside that modeled outcome is treated as a defect, not silently relabeled as a domain refusal. The [model test][machine-test] exercises typed failures, defects, interruption and terminal behavior.
4. **Runtime ownership:** the [Node entry point][cli-composition] supplies the inspector with Node services, merges the other service layers, sets local flag actor and deny-all approval, handles file error reporting and calls `NodeRuntime.runMain`. The [raw-handler test][inspect-test] uses a scoped temporary file, runs the real handler and encodes its output. The [layer identity test][layer-test] counts one construction for the same layer instance and two for fresh instances; the [scope test][scope-test] counts one release on success, failure and interruption. The [foreign runtime test fixture][runtime-fixture] uses `ManagedRuntime` with an explicit `dispose`; its [test][runtime-test] is **fixture evidence**, not proof of a Next host. Candidate: build process-owned pools once, supply principal/tenant/abort scope per invocation, test cleanup at the Promise boundary. Never cache an authenticated request context in a process-wide toolkit or RPC layer.
5. **Real host projections:** [`command.ts`][command] makes `stats` a CLI alias with positional path, human formatting and `--json`; [`surfaces.ts`][surfaces] places this operation in the CLI's loopback HTTP and stdio MCP sets. [CLI process assertions][cli-test] check human/JSON output, exit 1 for a missing file, stdio tool discovery and a code-mode invocation of `inspectFile`. [HTTP integration assertions][serve-test] use the generated client for success and `FileStatsError`, and fetch `/openapi.json` and `/docs`. This is a useful tracing specimen, **not** the proposed multi-tenant write or a recommendation to expose filesystem access remotely.

## Same semantics, different protocols

| Boundary | What the pin implements and what to test when adapting it |
| --- | --- |
| CLI | [`toCommand`][project-cli] maps struct fields to arguments/flags (complex values use JSON); drops absent values before whole-input decode; emits encoded JSON or a custom human rendering. Gated commands deny unless `--yes` or an explicitly configured prompt approves; `--yes` supplies an allow layer for that invocation. [CLI projection tests][pcli-test] cover refusal, opt-in prompt, explicit consent and reserved options. An unattended `--yes` is not an identity. |
| REST / OpenAPI | [`toHttpApi`][project-http] defaults to `POST /<name>` with a decoded body. Explicit routes split path fields from query (GET/DELETE) or body (POST/PUT/PATCH), then re-check merged input when needed. A prefix, request-derived service hooks, host errors and decode-refusal renderer belong to the host. Bodyless 400 for malformed input by default; contract errors default to 422 unless annotated, approval denial has its own 403. The explicit routed-handler guard treats undeclared failures as defects; do not infer that the same guard is used by the default POST branch. [Route/error tests][route-test] exercise merged checks, an empty 500 for undeclared routed failures and middleware failures; [default-POST tests][http-test] also assert OpenAPI and approval. Candidate: let one Hono adapter own HTTP routes/status/docs; test actual responses against emitted OpenAPI rather than registering a second hand-maintained router. |
| Effect RPC | [`toRpcGroup`][rpc-group] maps **contracts only** to payload/success/public failure codecs; [`toRpc`][project-rpc] builds the server handlers from implementations and captures their required service context. [RPC tests][rpc-test] assert invalid input before dispatch, reconstructed tagged errors and approval propagation. The [site backend][rpc-runtime] mounts only its content registry with JSON serialization, assets and flags. Candidate tRPC maps procedure names, input/output and safe error codes to the same server invocation; it is not wire-compatible with Effect RPC by assumption. Prove errors across a real client, not just TypeScript inference. |
| MCP toolkit | [`toToolkit`][project-tools] derives tools, schemas and hint annotations and binds implementations to a layer. Empty structs have a special empty-object schema and explicit decode. [Toolkit tests][tools-test] check advertised constraints, real `tools/call`, declared failures and approval denial as tool errors (`isError`, public text), not HTTP statuses. The [site MCP server][site-mcp] selects protocol sets, allowed origins and a feedback-enabled list. The list and origin configuration are exposure controls, not permission to run a listed operation. |
| Code mode | [`toCodeMode`][code-mode] exposes **search** and **execute**, not one MCP tool per operation. It generates discovery/catalog signatures and a synthetic execute capability. If any selected operation needs approval, execute itself needs approval, even before a subcall; the inner call still goes through its handler. Host dispatch looks up a name in the selected map, decodes arguments and encodes output or declared failure. An execution diagnostic fails the outer tool rather than looking like a successful domain result. [Code-mode tests][code-test] cover these protocol behaviors; [context tests][context-test] exercise captured services. Sandbox is a host-supplied port: the [CLI][surfaces] selects a subprocess; [site code][site-sandbox] uses a Worker loader. No evidence here for arbitrary code execution safety in self-hosted Blacknest. Omit by default; an opt-in profile would need isolation, budget, cancellation, log privacy and per-subcall authorization proofs. |
| Browser WebMCP | [`toWebMcp`][webmcp] accepts contracts and typed invokers, not server handlers. It decodes JSON, derives *hints* for consequential/read-only operations, encodes the result, projects safe-by-contract error text and combines page/call abort signals. The [reader registration][web-register] uses an [explicit list][web-list] and a remote RPC client. [Browser projection tests][webmcp-test] cover invalid input/no dispatch, typed text and abort. Do not trust browser confirmation, hidden controls or registration as server policy. |

### Approval is not authorization

There are **three** different mechanisms here:

- **Consent:** the [`Approval` service][approval] takes a name and decoded input, not a principal/tenant. Gated contracts gain an environment requirement and a typed [`ApprovalDenied`][approval-error]. Host wiring decides whether to allow, deny or prompt. There is even an intentional input-sensitive exception: [`flip_feature_flag`][flag-contracts] declares approval, but the [implementation][flag-impl] supplies an approving service for the `off` target. The CLI registry adds flag writes to commands, not automatically to REST/MCP. Contract metadata alone is not the whole decision.
- **Authentication and resources:** [RPC session middleware][person-middleware] can validate a session and provide `CurrentPerson`; this is not universally installed by `toRpc`. [`learnFeedback`][feedback-impl] asks for a credential for its own capability, checks the card, and saves under the derived person. Its [identity service][feedback-auth] checks grant/scope, signed credential, expiry and backing device. [Feedback integration tests][feedback-test] exercise a valid and invalid token via both HTTP and MCP. The [workshop handlers][help] separately check operator authority or bind report lookup to the signed-in attendee. These are real, **specific** controls; there is no common policy requirement in the generic [contract][contract] or [dispatcher][implement].
- **Exposure:** the [site capability lists][site-caps] and [HTTP composition][site-app] choose which methods exist in a deployment. The list named `authenticatedCapabilities` adds feedback operations; enabling the list is not evidence that every invocation has been authenticated. Discovery may also disclose operation names. Keep admission to the registry separate from permission on a particular resource.

**Blacknest candidate, pending [reference-contract decision #6](https://github.com/mesterM12/blacknest/issues/6):** require each operation to declare public or protected policy explicitly; deny unclassified operations. Authenticate at each host and inject trusted caller/tenant, not asserted payload fields. Run policy over the decoded action/resource before effects and require tenant-scoped persistence for writes. Require consent *in addition* for selected operations. Never supply blanket process-level approval for a public endpoint. Test a forbidden caller with approval granted and an authorized caller with approval denied; both must leave business state unchanged. Use redacted denial audit records if needed; a denial audit is not a business write.

### What can safely cross a boundary?

[`wireFailureSchema`][wire] strips `cause` while walking declared struct/union/array/suspended failure shapes. A required cause can decode as `null`; the actual cause stays local and a top-level cause may be logged. The [privacy tests][privacy-test] inspect serialized HTTP/RPC/tool failures and a code-mode invoker; they also **document a limit**: nested undeclared fields in opaque shapes survive. This is not general secret scrubbing; even `FileStatsError` intentionally exposes `path` and `reason`. Approvals, toolkit errors, web text, CLI stderr and observability are separate channels. Candidate: allowlist public error fields and messages, keep detailed causes behind a redacted server logger, distinguish invalid input / unauthenticated / forbidden / domain refusal / defect. Test the actual serialized response, logs and traces with planted sentinel values. Never surface an internal exception simply because a TypeScript type accepts it.

## Replacing Foldkit without moving the authority

The [reader server][reader-server] renders with flags and handles `/rpc` by forwarding through server bindings; `/__rat` is not a public reader route. The [browser entry][reader-client] hydrates model, update, subscriptions and view with a query service. [Document queries][queries] build a client from search/read contracts and cache responses; the [protocol][reader-protocol] fetches `/rpc`. That cache is not the authoritative store. [Scene tests][scene] cover accessible controls, loading and stale responses. The [production build test][bundle] inspects emitted code and source maps for devtools/test identities, and demonstrates the check can find them in a development build. This is stronger than a naming convention, not a proof that *no* sensitive data can ever be included.

**Candidate Next/React boundary:** server components render safe DTOs; client components own input, focus, pending/error and stale-response handling. A server action, tRPC procedure or Hono endpoint may adapt the request, never implement the policy anew. Keep services, DB, secret/session lookup, worker bindings and runtime assembly in server-only modules. Replace Foldkit hydration/update/scene APIs with React behavior tests and a production Next artifact test with a negative control. Keep XState **selective**: use it for lifecycle/terminal transitions with a real reason to model cancellation or recovery; keep I/O in Effect services. The inspected scoped actor is not a durable job engine or a mandate for one actor per component.

## What would change the decision?

| Candidate acceptance test | Upstream evidence it extends, not a substitute for it |
| --- | --- |
| Build a cold-cloned process runtime once; run parallel calls for different identities; abort a request and shut down; assert no privileges cross calls and resources close exactly once. | [Layer construction][layer-test], [scoped release][scope-test], [foreign-boundary fixture][runtime-test]. |
| Pick one persisted operation. Exercise it through authorized CLI/HTTP/tRPC/MCP and UI paths that are actually selected. Malformed inputs, missing/wrong tenant or scope, denied consent and undeclared failure must return deliberate protocol errors, not mutate data or disclose secrets. An unselected operation must not be callable. | [`inspectFile` process][cli-test], [HTTP][serve-test], [feedback auth][feedback-test], [error privacy][privacy-test]. The [RunLog suite][db-test] compares local SQLite and PGlite adapters; it is neither a cross-tenant policy test nor a deployed Postgres proof. |
| Against exact pins, test positive **and** negative schema/type inference, compiled server-only imports, React hydration/accessibility and stable public error mapping. Then run the slice against the selected self-hosted store/Compose profile. | [Projection tests][rpc-test], [UI artifact test][bundle], [upstream provider test][provider-test] for a dev Cloudflare/D1 fixture, **not** Compose. See [compatibility lab #7](https://github.com/mesterM12/blacknest/issues/7). |

The sibling [harness audit](https://github.com/mesterM12/blacknest/blob/research/harness/research/ratstack-harness-audit.md) and [licensing review](https://github.com/mesterM12/blacknest/blob/research/harness/research/upstream-licensing.md) belong to [#3](https://github.com/mesterM12/blacknest/issues/3); [deployment ownership](https://github.com/mesterM12/blacknest/blob/research/infra/research/ratstack-infrastructure.md) belongs to [#4](https://github.com/mesterM12/blacknest/issues/4). Those branch links track companion research; upstream source links below are immutable. None of these findings selects production pins, authorizes vendoring or establishes merge enforcement.

[pin]: https://github.com/joelhooks/rat-stack/tree/ff964a94600e77b99c2613e50b398b1751b8937c
[workspace]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/pnpm-workspace.yaml
[lock]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/pnpm-lock.yaml
[cap-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/package.json
[core-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/package.json
[site-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/package.json
[web-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/package.json
[auth-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/auth/package.json
[catalog-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/catalog/package.json
[infra-pkg]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/infra/package.json
[operator-api]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/catalog/src/OperatorApi.api.ts
[operator-token]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/catalog/src/OperatorToken.ts
[runlog]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/database/src/run-log.ts
[store]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/database/src/store.ts
[db-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/database/test/run-log.test.ts
[cli-composition]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/cli/src/cli.ts
[surfaces]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/cli/src/surfaces.ts
[command]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/cli/src/command.ts
[site-caps]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/src/capabilities/index.ts
[site-app]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/src/app.ts
[site-sandbox]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/src/sandbox-worker-loader.ts
[site-mcp]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/src/mcp-surface.ts
[domain-contracts]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/contracts.ts
[contract]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/contract.ts
[implement]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/implement.ts
[watch]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/call-watch.ts
[inspect]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/inspect-file.ts
[machine]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/inspect-machine.ts
[inspector]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/file-inspector.ts
[stats]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/stats.ts
[machine-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/test/inspect-machine.model.test.ts
[inspect-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/test/inspect-file.test.ts
[layer-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/test/layer-composition.test.ts
[scope-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/test/scoped-resource.test.ts
[runtime-fixture]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/fixtures/wiki/foreign-runtime-boundary.ts
[runtime-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/runtime-boundary.test.ts
[cli-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/cli/test/cli.e2e.test.ts
[serve-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/cli/test/serve.test.ts
[project-cli]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-command.ts
[pcli-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-command.test.ts
[project-http]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-http-api.ts
[http-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-http-api.test.ts
[route-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-http-api-routes.test.ts
[rpc-group]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-rpc-group.ts
[project-rpc]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-rpc.ts
[rpc-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-rpc.test.ts
[rpc-runtime]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/src/rpc-backend-runtime.ts
[project-tools]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-toolkit.ts
[tools-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-toolkit.test.ts
[code-mode]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-code-mode.ts
[code-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-code-mode.test.ts
[context-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/code-mode-context.test.ts
[webmcp]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/to-web-mcp.ts
[web-register]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/src/client/web-mcp.ts
[web-list]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/src/client/web-mcp-contracts.ts
[webmcp-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/to-web-mcp.test.ts
[approval]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/approval.ts
[approval-error]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/approval-denied.ts
[flag-contracts]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/flag-contracts.ts
[flag-impl]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/flag-write-capabilities.ts
[person-middleware]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/auth/src/current-person-middleware.ts
[feedback-impl]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/learn/src/feedback-capabilities.ts
[feedback-auth]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/auth/src/feedback.ts
[feedback-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/test/feedback-auth.test.ts
[help]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/core/src/tokenmaxx-help-handlers.ts
[wire]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/src/wire-failure.ts
[privacy-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/packages/capability/test/failure-privacy.test.ts
[reader-server]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/src/entry.server.ts
[reader-client]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/src/client/entry.ts
[queries]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/src/client/docs/queries.ts
[reader-protocol]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/src/client/rpc.ts
[scene]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/test/docs.scene.test.ts
[bundle]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/web/test/production-bundle.test.ts
[provider-test]: https://github.com/joelhooks/rat-stack/blob/ff964a94600e77b99c2613e50b398b1751b8937c/apps/site/test/cold-auth-runtime.test.ts
