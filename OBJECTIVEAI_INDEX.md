# ObjectiveAI Index

> **Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using **ensembles of LLMs**. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

- **API:** https://api.objective-ai.io
- **Website:** https://objective-ai.io
- **npm:** [objectiveai](https://www.npmjs.com/package/objectiveai)
- **crates.io:** [objectiveai](https://crates.io/crates/objectiveai)
- **License:** MIT

---

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Repository Structure](#repository-structure)
3. [objectiveai-rs (Rust SDK)](#objectiveai-rs-rust-sdk)
4. [objectiveai-api (API Server)](#objectiveai-api-api-server)
5. [objectiveai-js (TypeScript SDK)](#objectiveai-js-typescript-sdk)
6. [objectiveai-rs-wasm-js (WASM Bindings)](#objectiveai-rs-wasm-js-wasm-bindings)
7. [objectiveai-function-agent-js (Function Agent)](#objectiveai-function-agent-js-function-agent)
8. [objectiveai-web (Web Interface)](#objectiveai-web-web-interface)
9. [objectiveai-github-discord-notifier](#objectiveai-github-discord-notifier)
10. [Key Learnings](#key-learnings)

---

## Core Concepts

### Ensemble LLM

A fully-specified configuration of a single upstream LLM including model identity (e.g. `openai/gpt-4o`), prompt structure (prefix/suffix messages), decoding parameters (temperature, top_p, etc.), and output mode (`instruction`, `json_schema`, `tool_call`). **Content-addressed:** IDs are computed deterministically from the definition using XXHash3-128 (22-char base62-encoded).

### Ensemble

A collection of Ensemble LLMs used together for voting. Ensembles are **immutable** (any change produces a new ID) and do **not** contain weights -- weights are execution-time parameters. Duplicate LLMs are merged by summing counts. Total LLM count must be 1-128.

### Weights

Execution-time parameters controlling each LLM's influence. Weights are external to Ensembles (the same Ensemble can behave differently with different weights), learnable via training (Profiles), and never baked into definitions.

### Vector Completions

The core primitive. Produces **scores**, not text:
1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses
4. Votes are combined using **weights** to produce **scores**
5. Returns a vector of scores that sums to 1

**Probabilistic Voting via Logprobs:** ObjectiveAI bypasses the sampler using logprobs to capture the model's full preference distribution. A prefix tree (`pfx.rs`) structures responses around logprobs limits (width = 20), enabling voting over hundreds of options while preserving probability information at each level.

### Functions

Composable scoring pipelines. **Data in -> Score(s) out.** Functions execute a list of **tasks**, where each task is either a Vector Completion or another Function. Functions produce either a **Scalar** (single score in [0, 1]) or a **Vector** (array of scores summing to ~1). Functions are hosted on GitHub as `function.json` at repository root, referenced by `owner/repo`.

### Profiles

Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs -- it learns optimal **weights** over fixed models. Training provides a dataset of inputs with expected outputs, and ObjectiveAI optimizes weights via loss computation. Profiles are GitHub-hosted as `profile.json`.

### Expression System

Functions use **expressions** for dynamic behavior via two languages:
- **JMESPath** (`{"$jmespath": "..."}`) -- JSON query language
- **Starlark** (`{"$starlark": "..."}`) -- Python-like configuration language

Expressions are used in `input_maps`, task `skip`/`map`/`input`/`output` fields, and `output_length`/`input_split`/`input_merge` for vector functions.

---

## Repository Structure

```
objectiveai/
├── CLAUDE.md                           # Comprehensive developer guide
├── README.md                           # Project overview with examples
├── Cargo.toml                          # Rust workspace (3 members)
├── package.json                        # npm workspace (3 members)
├── objectiveai-rs/                     # Rust SDK (core crate)
├── objectiveai-api/                    # API server (Axum-based)
├── objectiveai-rs-wasm-js/             # WASM bindings for browser/Node.js
├── objectiveai-js/                     # TypeScript SDK (npm: objectiveai)
├── objectiveai-function-agent-js/      # Claude agent for creating Functions
├── objectiveai-web/                    # Next.js web interface
└── objectiveai-github-discord-notifier/ # GitHub webhook -> Discord notifier
```

### Key Root Files

| File | Description |
|------|-------------|
| [`objectiveai/CLAUDE.md`](objectiveai/CLAUDE.md) | Comprehensive developer guide covering all concepts, modules, and design principles |
| [`objectiveai/README.md`](objectiveai/README.md) | Project overview with examples, install instructions, and concept table |
| [`objectiveai/Cargo.toml`](objectiveai/Cargo.toml) | Rust workspace: `objectiveai-api`, `objectiveai-rs`, `objectiveai-rs-wasm-js` |
| [`objectiveai/package.json`](objectiveai/package.json) | npm workspace: `objectiveai-function-agent-js`, `objectiveai-js`, `objectiveai-web` |
| [`objectiveai/LICENSE`](objectiveai/LICENSE) | MIT License |

---

## objectiveai-rs (Rust SDK)

**Path:** [`objectiveai/objectiveai-rs/`](objectiveai/objectiveai-rs/)
**Crate:** `objectiveai` v0.1.5
**Purpose:** Core data structures, validation, deterministic ID computation, client-side Function compilation, and optional HTTP client.

### Key Dependencies

- `twox-hash` -- XXHash3-128 for content-addressed IDs
- `base62` -- ID encoding
- `serde`/`serde_json` -- Serialization with order preservation
- `jmespath` -- JMESPath expression evaluation
- `starlark` -- Starlark expression evaluation
- `rust_decimal` -- Precise decimal arithmetic for weights
- `reqwest` (optional `http` feature) -- HTTP client with SSE streaming

### File Index

| File | Key Types / Purpose |
|------|-------------------|
| [`src/lib.rs`](objectiveai/objectiveai-rs/src/lib.rs) | Module root: `auth`, `chat`, `ensemble`, `ensemble_llm`, `error`, `functions`, `prefixed_uuid`, `vector`, `http` (feature-gated) |
| [`src/error.rs`](objectiveai/objectiveai-rs/src/error.rs) | `ResponseError` (code + message), `StatusError` trait |
| **Ensemble LLM** | |
| [`src/ensemble_llm/mod.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/mod.rs) | Module: `ensemble_llm`, `output_mode`, `provider`, `reasoning`, `stop`, `verbosity` |
| [`src/ensemble_llm/ensemble_llm.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs) | `EnsembleLlmBase` (model config + decoding params), `EnsembleLlm` (validated with ID), `WithFallbacksAndCount<T>` |
| [`src/ensemble_llm/output_mode.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/output_mode.rs) | `OutputMode` enum: `Instruction`, `JsonSchema`, `ToolCall` |
| [`src/ensemble_llm/provider.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/provider.rs) | `Provider` (routing prefs: order, only, ignore, quantizations), `ProviderQuantization` |
| **Ensemble** | |
| [`src/ensemble/mod.rs`](objectiveai/objectiveai-rs/src/ensemble/mod.rs) | `EnsembleBase`, `Ensemble` (validated, deduplicated, sorted LLMs, 1-128 count) |
| **Chat Completions** | |
| [`src/chat/completions/mod.rs`](objectiveai/objectiveai-rs/src/chat/completions/mod.rs) | Module: `request`, `response` |
| [`src/chat/completions/request/chat_completion_create_params.rs`](objectiveai/objectiveai-rs/src/chat/completions/request/chat_completion_create_params.rs) | `ChatCompletionCreateParams` (messages, model, tools, streaming, backoff) |
| [`src/chat/completions/request/message.rs`](objectiveai/objectiveai-rs/src/chat/completions/request/message.rs) | `Message` enum (Developer, System, User, Assistant, Tool), `MessageExpression` (expression variant) |
| [`src/chat/completions/request/model.rs`](objectiveai/objectiveai-rs/src/chat/completions/request/model.rs) | `Model` enum: `Id(String)` or `Provided(EnsembleLlmBase)` |
| [`src/chat/completions/response/unary/mod.rs`](objectiveai/objectiveai-rs/src/chat/completions/response/unary/mod.rs) | `ChatCompletion`, `Choice`, `Message`, `ToolCall` |
| [`src/chat/completions/response/streaming/`](objectiveai/objectiveai-rs/src/chat/completions/response/streaming/) | `ChatCompletionChunk` and streaming delta types |
| **Vector Completions** | |
| [`src/vector/completions/mod.rs`](objectiveai/objectiveai-rs/src/vector/completions/mod.rs) | Module: `cache`, `request`, `response` |
| [`src/vector/completions/request/vector_completion_create_params.rs`](objectiveai/objectiveai-rs/src/vector/completions/request/vector_completion_create_params.rs) | `VectorCompletionCreateParams` (messages, ensemble, profile/weights, responses, retry/cache/rng) |
| [`src/vector/completions/request/ensemble.rs`](objectiveai/objectiveai-rs/src/vector/completions/request/ensemble.rs) | `Ensemble` enum: `Id(String)` or `Provided(EnsembleBase)` |
| [`src/vector/completions/response/`](objectiveai/objectiveai-rs/src/vector/completions/response/) | `Vote`, `Usage`, unary/streaming response types |
| **Functions** | |
| [`src/functions/mod.rs`](objectiveai/objectiveai-rs/src/functions/mod.rs) | Module: `executions`, `expression`, `function`, `profile`, `profiles`, `response`, `task` |
| [`src/functions/function.rs`](objectiveai/objectiveai-rs/src/functions/function.rs) | `Function` enum (Remote/Inline), `RemoteFunction` (Scalar/Vector), `InlineFunction` (Scalar/Vector), compile methods |
| [`src/functions/task.rs`](objectiveai/objectiveai-rs/src/functions/task.rs) | `TaskExpression` -> `Task` (compiled), variants: `ScalarFunction`, `VectorFunction`, `VectorCompletion`, `CompiledTask` (One/Many) |
| [`src/functions/profile.rs`](objectiveai/objectiveai-rs/src/functions/profile.rs) | `Profile` (Remote/Inline), `TaskProfile` (RemoteFunction/InlineFunction/VectorCompletion), weights as `Vec<Decimal>` |
| [`src/functions/expression/expression.rs`](objectiveai/objectiveai-rs/src/functions/expression/expression.rs) | `Expression` enum (JMESPath/Starlark), `WithExpression<T>`, `OneOrMany<T>` |
| [`src/functions/expression/input.rs`](objectiveai/objectiveai-rs/src/functions/expression/input.rs) | `Input` enum (Object, Array, String, Integer, Number, Boolean, RichContentPart), `InputMaps`, `InputSchema` |
| [`src/functions/expression/params.rs`](objectiveai/objectiveai-rs/src/functions/expression/params.rs) | `Params` -- context for expression evaluation (input, map, output) |
| [`src/functions/executions/`](objectiveai/objectiveai-rs/src/functions/executions/) | Execution request/response types, `RetryToken` |
| **Auth** | |
| [`src/auth/mod.rs`](objectiveai/objectiveai-rs/src/auth/mod.rs) | Module: `api_key`, `request`, `response` |
| [`src/auth/api_key.rs`](objectiveai/objectiveai-rs/src/auth/api_key.rs) | `ApiKey` (prefixed UUID: `apk<uuid>`), `ApiKeyWithMetadata` |
| **HTTP Client** | |
| [`src/http/client.rs`](objectiveai/objectiveai-rs/src/http/client.rs) | `HttpClient` (reqwest-based, Bearer auth, SSE streaming with `[DONE]` handling) |
| [`src/http/error.rs`](objectiveai/objectiveai-rs/src/http/error.rs) | `HttpError` enum (deserialization, bad status, stream, request, API errors) |

---

## objectiveai-api (API Server)

**Path:** [`objectiveai/objectiveai-api/`](objectiveai/objectiveai-api/)
**Crate:** `objectiveai-api` v0.1.5
**Purpose:** Self-hostable Axum-based REST API server. Can be run locally or imported as a library.

### Key Dependencies

- `axum` (0.8.4) -- Web framework
- `tokio` (1.45) -- Async runtime
- `tower-http` -- CORS middleware
- `dashmap` -- Concurrent hash maps for caching
- `backoff` -- Exponential backoff for retries
- `envconfig`/`dotenv` -- Configuration management

### Running Locally

```bash
cd objectiveai-api
OPENROUTER_API_KEY=sk-or-... cargo run --release
```

### File Index

| File | Key Types / Purpose |
|------|-------------------|
| [`src/main.rs`](objectiveai/objectiveai-api/src/main.rs) | `Config` struct (env vars), 60+ Axum routes, SSE streaming, server entry point (default 0.0.0.0:5000) |
| [`src/lib.rs`](objectiveai/objectiveai-api/src/lib.rs) | Module root: `auth`, `chat`, `ctx`, `ensemble`, `ensemble_llm`, `error`, `functions`, `util`, `vector` |
| [`src/error.rs`](objectiveai/objectiveai-api/src/error.rs) | `ResponseErrorExt` trait -- converts `ResponseError` to Axum HTTP responses |
| [`src/util.rs`](objectiveai/objectiveai-api/src/util.rs) | `ChoiceIndexer` (atomic sequential indexing), `StreamOnce<T>` (single-item stream) |
| **Context & Dependency Injection** | |
| [`src/ctx/ctx.rs`](objectiveai/objectiveai-api/src/ctx/ctx.rs) | `Context<CTXEXT>` -- per-request state with ensemble caches (`DashMap` + `Shared<Receiver>` deduplication) |
| [`src/ctx/ctx_ext.rs`](objectiveai/objectiveai-api/src/ctx/ctx_ext.rs) | `ContextExt` trait -- `get_byok()` for BYOK API key retrieval |
| [`src/ctx/default_ctx_ext.rs`](objectiveai/objectiveai-api/src/ctx/default_ctx_ext.rs) | `DefaultContextExt` -- extracts OpenRouter BYOK from `authorization_openrouter` header |
| **Auth** | |
| [`src/auth/client.rs`](objectiveai/objectiveai-api/src/auth/client.rs) | `Client<CTXEXT>` trait -- create/disable API keys, BYOK, credits |
| [`src/auth/objectiveai.rs`](objectiveai/objectiveai-api/src/auth/objectiveai.rs) | `ObjectiveAiClient` -- delegates to ObjectiveAI HTTP API |
| **Chat Completions** | |
| [`src/chat/completions/client.rs`](objectiveai/objectiveai-api/src/chat/completions/client.rs) | `Client<CTXEXT, FENSLLM, CUSG>` -- chat with backoff (6 configurable params), unary/streaming, usage tracking |
| [`src/chat/completions/error.rs`](objectiveai/objectiveai-api/src/chat/completions/error.rs) | `Error` enum -- upstream, fetch, not-found, invalid, multiple errors |
| [`src/chat/completions/upstream/upstream.rs`](objectiveai/objectiveai-api/src/chat/completions/upstream/upstream.rs) | `Upstream` enum (currently: `OpenRouter`) |
| [`src/chat/completions/upstream/client.rs`](objectiveai/objectiveai-api/src/chat/completions/upstream/client.rs) | Routes to provider clients, BYOK injection with fallback |
| [`src/chat/completions/upstream/openrouter/`](objectiveai/objectiveai-api/src/chat/completions/upstream/openrouter/) | OpenRouter-specific request/response types and client |
| **Vector Completions** | |
| [`src/vector/completions/client.rs`](objectiveai/objectiveai-api/src/vector/completions/client.rs) | `Client<CTXEXT, FENSLLM, CUSG, FENS, FVVOTE, FCVOTE, VUSG>` -- orchestrates LLM voting |
| [`src/vector/completions/pfx.rs`](objectiveai/objectiveai-api/src/vector/completions/pfx.rs) | **Prefix tree for logprobs voting:** `Pfx` (A-T, 20 options), `PfxTree` (recursive branches/leaves), `PfxData` |
| [`src/vector/completions/cache/`](objectiveai/objectiveai-api/src/vector/completions/cache/) | Global vote cache client |
| [`src/vector/completions/cache_vote_fetcher/`](objectiveai/objectiveai-api/src/vector/completions/cache_vote_fetcher/) | Fetch votes from global cache |
| [`src/vector/completions/completion_votes_fetcher/`](objectiveai/objectiveai-api/src/vector/completions/completion_votes_fetcher/) | Fetch votes from historical completions (retries) |
| [`src/vector/completions/get_vote.rs`](objectiveai/objectiveai-api/src/vector/completions/get_vote.rs) | Vote retrieval logic |
| [`src/vector/completions/response_key.rs`](objectiveai/objectiveai-api/src/vector/completions/response_key.rs) | Response key generation for matching |
| [`src/vector/completions/vector_responses.rs`](objectiveai/objectiveai-api/src/vector/completions/vector_responses.rs) | Response transformation utilities |
| **Functions** | |
| [`src/functions/client.rs`](objectiveai/objectiveai-api/src/functions/client.rs) | `Client<CTXEXT, FFN, RTRVL>` -- list, get, get_usage for functions |
| [`src/functions/flat_task_profile.rs`](objectiveai/objectiveai-api/src/functions/flat_task_profile.rs) | **Core flattening logic (~1008 lines):** `FlatTaskProfile` enum (Function, MapFunction, VectorCompletion, MapVectorCompletion), `get_flat_task_profile()` -- recursively flattens nested Function+Profile trees for parallel execution |
| [`src/functions/executions/client.rs`](objectiveai/objectiveai-api/src/functions/executions/client.rs) | `compute_weighted_function_output()` -- L1-normalized weighted averaging, `apply_task_output_expression()` -- validates scalar [0,1] / vector sum ~1 |
| [`src/functions/executions/error.rs`](objectiveai/objectiveai-api/src/functions/executions/error.rs) | `Error` enum -- 15+ variants for all failure modes |
| [`src/functions/function_fetcher/`](objectiveai/objectiveai-api/src/functions/function_fetcher/) | Fetches `function.json` from GitHub repos |
| [`src/functions/profile_fetcher/`](objectiveai/objectiveai-api/src/functions/profile_fetcher/) | Fetches `profile.json` from GitHub repos |
| [`src/functions/profiles/`](objectiveai/objectiveai-api/src/functions/profiles/) | Profile operations and computations |
| [`src/functions/pair_retrieval_client/`](objectiveai/objectiveai-api/src/functions/pair_retrieval_client/) | Lists function-profile pairs |
| **Ensemble / Ensemble LLM** | |
| [`src/ensemble/client.rs`](objectiveai/objectiveai-api/src/ensemble/client.rs) | `Client<CTXEXT, FENS, RTRVL>` -- list, get, get_usage |
| [`src/ensemble/fetcher/`](objectiveai/objectiveai-api/src/ensemble/fetcher/) | `Fetcher<CTXEXT>` trait, `CachingFetcher` (per-request dedup via DashMap + Shared Receiver) |
| [`src/ensemble_llm/client.rs`](objectiveai/objectiveai-api/src/ensemble_llm/client.rs) | `Client<CTXEXT, FENSLLM, RTRVL>` -- list, get, get_usage |
| [`src/ensemble_llm/fetcher/`](objectiveai/objectiveai-api/src/ensemble_llm/fetcher/) | Same caching fetcher pattern as Ensemble |

### API Routes (60+)

Organized into: Chat Completions, Vector Completions, Functions, Profiles, Function-Profile Pairs, Auth (API keys, BYOK, credits), Ensembles, Ensemble LLMs.

---

## objectiveai-js (TypeScript SDK)

**Path:** [`objectiveai/objectiveai-js/`](objectiveai/objectiveai-js/)
**Package:** `objectiveai` v1.4.0
**Purpose:** Type-safe TypeScript SDK for the ObjectiveAI API with Zod runtime validation, dual ESM/CJS output, and WASM integration.

### Key Dependencies

- `zod` (^4.3.5) -- Runtime validation schemas
- TypeScript 5.9.3, `tsup` -- Build tooling

### File Index

| File | Key Types / Purpose |
|------|-------------------|
| [`src/index.ts`](objectiveai/objectiveai-js/src/index.ts) | Module root: Auth, Chat, Ensemble, EnsembleLlm, Functions, Vector, Error, Client, Stream |
| [`src/client.ts`](objectiveai/objectiveai-js/src/client.ts) | `ObjectiveAI` class -- `get_unary`, `post_unary`, `get_streaming`, `post_streaming`, `delete_unary`, `delete_streaming`; `ObjectiveAIOptions` (apiKey, apiBase) |
| [`src/error.ts`](objectiveai/objectiveai-js/src/error.ts) | `ObjectiveAIError` (code + message), `ObjectiveAIFetchError` extends Error |
| [`src/stream.ts`](objectiveai/objectiveai-js/src/stream.ts) | `Stream<T>` -- AsyncIterable SSE parser, `[DONE]` handling, `abort()`, `toArray()` |
| [`src/json.ts`](objectiveai/objectiveai-js/src/json.ts) | `JsonValue`, `JsonValueExpression` -- recursive JSON types with expression support |
| **Auth** | |
| [`src/auth/api_key/api_key.ts`](objectiveai/objectiveai-js/src/auth/api_key/api_key.ts) | `ApiKey` (format: `apk` + 32 hex), `ApiKeyWithMetadata` |
| [`src/auth/api_key/http.ts`](objectiveai/objectiveai-js/src/auth/api_key/http.ts) | `list()`, `create()`, `disable()` |
| [`src/auth/credits/credits.ts`](objectiveai/objectiveai-js/src/auth/credits/credits.ts) | `Credits` (credits, total_purchased, total_used) |
| [`src/auth/credits/http.ts`](objectiveai/objectiveai-js/src/auth/credits/http.ts) | `retrieve()` |
| **Chat Completions** | |
| [`src/chat/completions/request/chat_completion_create_params.ts`](objectiveai/objectiveai-js/src/chat/completions/request/chat_completion_create_params.ts) | `ChatCompletionCreateParams` (streaming/non-streaming discriminated union) |
| [`src/chat/completions/request/message.ts`](objectiveai/objectiveai-js/src/chat/completions/request/message.ts) | `Message` (Developer, System, User, Assistant, Tool), `SimpleContent`, `RichContent` (text, image, audio, video, file), expression variants |
| [`src/chat/completions/request/model.ts`](objectiveai/objectiveai-js/src/chat/completions/request/model.ts) | `Model` -- string ID or inline `EnsembleLlmBase` |
| [`src/chat/completions/request/tool.ts`](objectiveai/objectiveai-js/src/chat/completions/request/tool.ts) | `FunctionTool`, `FunctionToolDefinition` (name, description, parameters, strict) |
| [`src/chat/completions/request/response_format.ts`](objectiveai/objectiveai-js/src/chat/completions/request/response_format.ts) | Text, JsonObject, JsonSchema, Grammar, Python response formats |
| [`src/chat/completions/request/provider.ts`](objectiveai/objectiveai-js/src/chat/completions/request/provider.ts) | `Provider` -- data_collection, zdr, sort, max_price, throughput/latency constraints |
| [`src/chat/completions/response/unary/chat_completion.ts`](objectiveai/objectiveai-js/src/chat/completions/response/unary/chat_completion.ts) | `ChatCompletion` (id, choices, usage, model, upstream_model) |
| [`src/chat/completions/response/streaming/chat_completion_chunk.ts`](objectiveai/objectiveai-js/src/chat/completions/response/streaming/chat_completion_chunk.ts) | `ChatCompletionChunk`, `merged()` static method |
| **Ensemble / Ensemble LLM** | |
| [`src/ensemble/ensemble.ts`](objectiveai/objectiveai-js/src/ensemble/ensemble.ts) | `EnsembleBase`, `Ensemble` (with ID) |
| [`src/ensemble/http.ts`](objectiveai/objectiveai-js/src/ensemble/http.ts) | `list()`, `retrieve()`, `retrieveUsage()` |
| [`src/ensemble_llm/ensemble_llm.ts`](objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts) | `EnsembleLlmBase` (model, output_mode, prefix/suffix_messages, all decoding params), `EnsembleLlm`, `WithFallbacksAndCount` |
| [`src/ensemble_llm/http.ts`](objectiveai/objectiveai-js/src/ensemble_llm/http.ts) | `list()`, `retrieve()`, `retrieveUsage()` |
| **Vector Completions** | |
| [`src/vector/completions/http.ts`](objectiveai/objectiveai-js/src/vector/completions/http.ts) | `create()` (streaming/unary), `retrieve()` (historical votes) |
| **Functions** | |
| [`src/functions/function.ts`](objectiveai/objectiveai-js/src/functions/function.ts) | `InlineScalarFunction`, `InlineVectorFunction`, `RemoteScalarFunction`, `RemoteVectorFunction` |
| [`src/functions/task.ts`](objectiveai/objectiveai-js/src/functions/task.ts) | `ScalarFunctionTask`, `VectorFunctionTask`, `VectorCompletionTask`, expression variants, `CompiledTask` (One/Many/null) |
| [`src/functions/profile.ts`](objectiveai/objectiveai-js/src/functions/profile.ts) | `InlineProfile`, `RemoteProfile`, `TaskProfile` (RemoteFunction/InlineFunction/VectorCompletion) |
| [`src/functions/expression/expression.ts`](objectiveai/objectiveai-js/src/functions/expression/expression.ts) | `JMESPathExpression`, `StarlarkExpression`, `Expression` union |
| [`src/functions/expression/input.ts`](objectiveai/objectiveai-js/src/functions/expression/input.ts) | `InputSchema` (10+ discriminated union variants), `InputValue`, `InputValueExpression` |
| [`src/functions/executions/request/function_execution_create_params.ts`](objectiveai/objectiveai-js/src/functions/executions/request/function_execution_create_params.ts) | 12 request variants (Remote/Inline x Function/Profile x Streaming/NonStreaming) |
| [`src/functions/executions/http.ts`](objectiveai/objectiveai-js/src/functions/executions/http.ts) | `create()` with overloads for all parameter combinations |
| [`src/functions/executions/response/unary/function_execution.ts`](objectiveai/objectiveai-js/src/functions/executions/response/unary/function_execution.ts) | `FunctionExecution` (id, tasks, output, retry_token, usage) |
| [`src/functions/http.ts`](objectiveai/objectiveai-js/src/functions/http.ts) | `list()`, `retrieve()`, `retrieveUsage()`, `listPairs()`, `retrievePair()`, `retrievePairUsage()` |

---

## objectiveai-rs-wasm-js (WASM Bindings)

**Path:** [`objectiveai/objectiveai-rs-wasm-js/`](objectiveai/objectiveai-rs-wasm-js/)
**Crate:** `objectiveai-wasm-js` v0.1.5
**Purpose:** WebAssembly bindings enabling browser/Node.js access to Rust SDK for client-side validation and compilation without server round-trips.

### Dependencies

- `objectiveai` (local, default-features disabled -- no HTTP)
- `wasm-bindgen` (0.2.105) -- Rust <-> JS bindings
- `serde-wasm-bindgen` (0.6.5) -- JSON serialization bridge

### Exported Functions

| File | Function | Purpose |
|------|----------|---------|
| [`src/lib.rs`](objectiveai/objectiveai-rs-wasm-js/src/lib.rs) | `validateEnsembleLlm(llm)` | Validate config and compute content-addressed ID |
| | `validateEnsemble(ensemble)` | Validate all LLMs and compute ensemble ID |
| | `validateFunctionInput(function, input)` | Validate input against JSON Schema |
| | `compileFunctionInputMaps(function, input)` | Evaluate `input_maps` expressions -> 2D array |
| | `compileFunctionTasks(function, input)` | Compile all task expressions -> `null` / `{One: task}` / `{Many: [tasks]}` |
| | `compileFunctionOutputLength(function, input)` | Evaluate `output_length` expression for vector functions |
| | `compileFunctionInputSplit(function, input)` | Evaluate `input_split` to partition input |
| | `compileFunctionInputMerge(function, input)` | Evaluate `input_merge` to recombine inputs |
| | `promptId(prompt)` | Compute content-addressed ID for messages array |
| | `toolsId(tools)` | Compute content-addressed ID for tools array |
| | `vectorResponseId(response)` | Compute content-addressed ID for response option |

---

## objectiveai-function-agent-js (Function Agent)

**Path:** [`objectiveai/objectiveai-function-agent-js/`](objectiveai/objectiveai-function-agent-js/)
**Package:** `@objectiveai/function-agent` v0.1.0
**Purpose:** Claude Code agent SDK/CLI for autonomously creating ObjectiveAI Functions and Profiles.

### Key Dependencies

- `@anthropic-ai/claude-agent-sdk` (^0.2.29) -- Claude agent framework
- `objectiveai` (*) -- ObjectiveAI core library
- `zod` (^4.3.5) -- Schema validation

### CLI Commands

```bash
objectiveai-function-agent invent [spec] [--depth N]
objectiveai-function-agent handle-issues
```

### File Index

| File | Purpose |
|------|---------|
| [`src/index.ts`](objectiveai/objectiveai-function-agent-js/src/index.ts) | SDK exports: Claude, GitHub, init, assets, build, test, ApiServer, logging |
| [`src/cli.ts`](objectiveai/objectiveai-function-agent-js/src/cli.ts) | CLI entry point: `invent` and `handle-issues` commands |
| [`src/init.ts`](objectiveai/objectiveai-function-agent-js/src/init.ts) | Workspace init: git repo, submodule, fetch random function-profile examples |
| [`src/build.ts`](objectiveai/objectiveai-function-agent-js/src/build.ts) | `buildFunction()` / `buildProfile()` from component JSON files, default ensemble (5 LLMs: GPT-4, Gemini, DeepSeek, GPT-4o-mini, Grok) |
| [`src/test.ts`](objectiveai/objectiveai-function-agent-js/src/test.ts) | Validation suite: schema, example inputs (10-100), task compilation, execution testing |
| [`src/apiServer.ts`](objectiveai/objectiveai-function-agent-js/src/apiServer.ts) | Spawns local Rust API server (`cargo run`), 10-min startup timeout |
| [`src/github/index.ts`](objectiveai/objectiveai-function-agent-js/src/github/index.ts) | GitHub integration via `gh` CLI: issues, PRs, repo creation, submodule management |
| [`src/claude/index.ts`](objectiveai/objectiveai-function-agent-js/src/claude/index.ts) | Claude agent workflows: prepare + invent |
| [`src/claude/prepare/index.ts`](objectiveai/objectiveai-function-agent-js/src/claude/prepare/index.ts) | 8-step preparation: init, learn framework, learn examples, SPEC, type, github name, ESSAY, issues |
| [`src/claude/invent/index.ts`](objectiveai/objectiveai-function-agent-js/src/claude/invent/index.ts) | Invention: routes to `inventVectorTasks()` (depth=0) or `inventFunctionTasks()` (depth>0) |

---

## objectiveai-web (Web Interface)

**Path:** [`objectiveai/objectiveai-web/`](objectiveai/objectiveai-web/)
**Purpose:** Next.js 15 + React 19 web application for the ObjectiveAI platform.

### Key Dependencies

- Next.js 15.2.4, React 19
- next-auth 4.24.11 (multi-provider: Google, GitHub, Twitter, Reddit, IP)
- Tailwind CSS 4.1.4
- Stripe (payments integration)
- @dnd-kit (drag & drop), react-markdown, react-syntax-highlighter
- `objectiveai` (*) -- Core library integration

### Key Features

- Interactive API documentation (sidebar navigation)
- Account management (credits, API keys, OpenRouter BYOK)
- Multi-provider OAuth authentication
- Stripe billing integration
- Responsive design (mobile-first with Tailwind)

### File Index

| File | Purpose |
|------|---------|
| [`package.json`](objectiveai/objectiveai-web/package.json) | Dependencies and build scripts |
| [`src/app/layout.tsx`](objectiveai/objectiveai-web/src/app/layout.tsx) | Root layout: fonts (Inter, Roboto Mono), dark/light theme |
| [`src/app/page.tsx`](objectiveai/objectiveai-web/src/app/page.tsx) | Homepage -- redirects to `/docs` |
| [`src/provider.ts`](objectiveai/objectiveai-web/src/provider.ts) | Auth provider types (5 providers), token management with mutex refresh |
| [`src/app/docs/`](objectiveai/objectiveai-web/src/app/docs/) | API documentation pages |

---

## objectiveai-github-discord-notifier

**Path:** [`objectiveai/objectiveai-github-discord-notifier/`](objectiveai/objectiveai-github-discord-notifier/)
**Purpose:** Python FastAPI service that listens for GitHub webhooks and sends Discord notifications for PR/issue events.

### Key Files

| File | Purpose |
|------|---------|
| [`main.py`](objectiveai/objectiveai-github-discord-notifier/main.py) | FastAPI app: webhook handler (HMAC-SHA256 validation), Discord bot, health check |
| [`requirements.txt`](objectiveai/objectiveai-github-discord-notifier/requirements.txt) | Python dependencies: fastapi, uvicorn, discord.py, pydantic |
| [`Dockerfile`](objectiveai/objectiveai-github-discord-notifier/Dockerfile) | Python 3.12-slim container |
| [`cloudbuild.yaml`](objectiveai/objectiveai-github-discord-notifier/cloudbuild.yaml) | Google Cloud Build -> Cloud Run deployment |
| [`CLAUDE.md`](objectiveai/objectiveai-github-discord-notifier/CLAUDE.md) | Implementation specification |

---

## Key Learnings

### 1. Content-Addressed Everything

ObjectiveAI uses XXHash3-128 (base62 encoded, 22-char) for deterministic IDs on Ensemble LLMs, Ensembles, prompts, tools, and vector responses. Identical definitions always produce identical IDs, enabling reliable caching and deduplication.

### 2. Weights Are External to Definitions

This is a fundamental design choice: Ensembles define *which* LLMs vote, but *how much* each vote matters is determined at execution time by Profiles. The same Ensemble can behave completely differently with different weight configurations.

### 3. Probabilistic Voting via Logprobs

Rather than taking an LLM's discrete sampled answer, ObjectiveAI extracts the full probability distribution using logprobs. The prefix tree (`pfx.rs`) uses 20 labels (A-T) matching typical logprobs limits to support voting over hundreds of options while preserving confidence signals.

### 4. Composition via Functions

Functions call other Functions, creating nested scoring pipelines. The `flat_task_profile.rs` module (~1008 lines) recursively flattens these nested trees into parallel-executable leaf tasks (VectorCompletions). Profile weights at each level are used for L1-normalized weighted averaging.

### 5. Expression System (JMESPath + Starlark)

The most complex part of the SDK. Expressions enable dynamic task configuration: `skip` (conditional execution), `map` (iterate over input arrays), `input` (transform input per task), and `output` (transform results). This makes Functions highly flexible without code changes.

### 6. Cross-Environment Parity

The same core logic exists in Rust (authoritative), TypeScript (SDK), and WebAssembly (browser validation). The WASM bindings allow client-side Function compilation and validation without server round-trips.

### 7. Dependency Injection Pattern

The API server uses extensive Rust generics (`CTXEXT`, `FENS`, `FENSLLM`, `CUSG`, etc.) for dependency injection, enabling pluggable backends and BYOK (Bring Your Own Key) support. Per-request context with `DashMap` + `Shared<Receiver>` prevents duplicate concurrent fetches.

### 8. GitHub as a Registry

Functions and Profiles are hosted as `function.json` / `profile.json` at GitHub repository roots, referenced by `owner/repo` with optional commit SHA for immutability. This makes the ecosystem open and version-controlled.

### 9. No Fine-Tuning

ObjectiveAI's approach is to learn **weights** over fixed models rather than fine-tuning. This is faster, more interpretable, and composable -- you can mix and match different weight configurations with the same ensemble of models.

### 10. Agent Tooling

The `objectiveai-function-agent-js` package provides a Claude Code agent that can autonomously invent new Functions: it initializes workspaces, learns from examples, creates specifications, builds function/profile JSON, validates, tests, and publishes to GitHub -- all without human intervention.
