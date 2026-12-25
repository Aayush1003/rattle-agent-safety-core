# Rattle Agent Safety Core

A small research prototype for one useful boundary in AI-agent systems: deciding whether a proposed spend fits both the remaining budget and a per-action cap. The decision logic is written in Rattle so its contract can be checked alongside the implementation.

This is a deterministic library, not an agent, payment integration, or production security control. It has no network access and does not execute actions. Callers must use the approval result before updating state or triggering an external operation.

## Core API

- `authorize_spend(remaining, requested, per_action_limit)` approves only when the request is within both limits.
- `remaining_after_spend(remaining, requested)` computes the new balance and requires proof that the request is no greater than the available balance.

## Build

Rattle is an Anthropic research preview and currently supports x86-64 Linux. Its upstream README lists Bazelisk, Rust, about 16 GiB of memory for use, and a source bootstrap that can take several hours. It is not security audited and should not be used for production or verification of hostile code.

1. Clone the [Rattle repository](https://github.com/anthropics/rattle) beside this repository, keeping its checkout directory named `rattle`.
2. Build Rattle by following the upstream [build instructions](https://github.com/anthropics/rattle/tree/main/rattle#building-from-source).
3. From this repository, run:

   ```sh
   bazel build //:agent_safety
   ```

The `local_path_override` in `MODULE.bazel` points to `../rattle/rattle`, so the directory layout should be:

```text
parent/
  rattle/                    # anthropics/rattle checkout
  rattle-agent-safety-core/  # this project
```

## Scope and limitations

The contract concerns only two unsigned integer limits. It does not establish identity, authorization, transaction integrity, persistence, rate limits, or safety of a downstream tool. Rattle's own documented trust assumptions and proof gaps still apply; see the upstream [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md).
