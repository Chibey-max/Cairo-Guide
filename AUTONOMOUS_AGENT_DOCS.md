# Starknet Autonomous Agent Documentation

This guide describes a production-style pattern for building autonomous AI agents that execute safely on Starknet using Cairo.

## 1. Design Goal

An autonomous agent should:

- Accept high-level intent from users or systems.
- Decide actions with offchain AI logic.
- Enforce strict security and policy constraints onchain.
- Produce auditable execution trails.

The core principle is simple:

AI decides, Cairo enforces.

## 2. Architecture

| Layer | Responsibility |
| --- | --- |
| Client/Application | Submits objective (for example, rebalance or claim) |
| Agent Service (Offchain) | Generates execution plan |
| Policy Engine (Offchain) | Validates risk and compliance rules |
| Trusted Signer | Signs approved plan payload |
| Agent Contract (Onchain) | Verifies authorization and executes |
| Target Protocol Contracts | DEX, vaults, lending, governance |
| Observer/Indexer | Tracks events and execution status |

## 3. Threat Model

Design against these risks:

1. Unauthorized caller triggers sensitive actions.
2. Replay attack reuses old valid plans.
3. Agent calls unsafe contracts or unsafe selectors.
4. Offchain service is degraded and emits bad payloads.
5. No emergency stop during incident response.

Required controls:

- Trusted signer check
- Strict nonce progression
- Target and selector allowlists
- Pause switch
- High-signal execution events

## 4. Storage Model

```rust
#[storage]
struct Storage {
    owner: ContractAddress,
    trusted_signer: ContractAddress,
    nonce: u64,
    paused: bool,
    max_actions_per_tx: u32,
    allowed_targets: Map<ContractAddress, bool>,
    allowed_selectors: Map<felt252, bool>,
}
```

Field purpose:

- `owner`: governance/admin control.
- `trusted_signer`: authorized agent execution identity.
- `nonce`: replay protection.
- `paused`: emergency shutdown state.
- `max_actions_per_tx`: blast radius limiter.
- `allowed_targets` and `allowed_selectors`: execution boundary.

## 5. Contract Interface

```rust
#[starknet::interface]
trait IAutonomousAgent<TContractState> {
    fn execute_plan(
        ref self: TContractState,
        plan_id: felt252,
        nonce: u64,
        target: ContractAddress,
        selector: felt252,
        calldata: Span<felt252>,
    );

    fn set_target_permission(
        ref self: TContractState,
        target: ContractAddress,
        allowed: bool,
    );

    fn set_selector_permission(
        ref self: TContractState,
        selector: felt252,
        allowed: bool,
    );

    fn pause(ref self: TContractState, paused: bool);
    fn get_nonce(self: @TContractState) -> u64;
}
```

## 6. Execution Pipeline

`execute_plan` should validate in this order:

1. Contract is not paused.
2. Target is allowlisted.
3. Selector is allowlisted.
4. Incoming nonce equals current nonce.
5. Caller matches trusted signer.
6. Execute call.
7. Increment nonce.
8. Emit event.

Recommended event:

```rust
#[derive(Drop, starknet::Event)]
struct PlanExecuted {
    plan_id: felt252,
    nonce: u64,
    target: ContractAddress,
    selector: felt252,
}
```

## 7. Policy Management

Admin capabilities should include:

- Allow or block target contracts.
- Allow or block selectors.
- Rotate trusted signer.
- Pause or unpause execution.

All admin methods should enforce owner checks.

## 8. Testing Matrix (Starknet Foundry)

Minimum test suite:

1. Trusted signer executes valid plan.
2. Non-trusted caller is rejected.
3. Reusing nonce is rejected.
4. Blocked target is rejected.
5. Blocked selector is rejected.
6. Paused contract rejects execution.
7. Non-owner cannot update policy.
8. Owner can rotate signer and policy updates take effect.

## 9. Operational Guidance

For real deployments:

- Use short-lived signed payload windows.
- Add monitoring for failed execution spikes.
- Emit structured plan IDs that map to offchain traces.
- Keep signer keys in hardened custody.
- Add staged rollout with circuit breaker defaults.

## 10. Exam Answer Template

If asked to build an autonomous AI agent in Cairo, structure answers like this:

1. Define offchain/onchain split.
2. Present secure storage model.
3. Implement guarded `execute_plan`.
4. Add policy management functions.
5. Add event schema and replay-protection tests.

This communicates both architecture maturity and Starknet security discipline.
