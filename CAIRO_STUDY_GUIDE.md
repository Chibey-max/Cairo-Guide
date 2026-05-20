# Cairo And Starknet Contract Study Guide

This guide is for solving Cairo/Starknet questions when you do not know the exact area in advance. Use it as a pattern book: identify what the question is asking, find the closest pattern, then adapt the names and logic.

The examples are written for modern Cairo 2.x style Starknet contracts.

## How To Use Documentation In A Test

Do not try to read whole documentation pages during a test. Search for the exact feature pattern.

Good searches:

```text
Cairo Book storage map
Cairo Starknet constructor contract
Cairo Starknet events
Cairo get_caller_address
Cairo contract dispatcher
Starknet Foundry deploy contract test
OpenZeppelin Cairo Ownable component
Cairo Array Span Option Result
```

When you find an example:

1. Copy the imports and attributes.
2. Rename the contract, interface, functions, and storage fields.
3. Keep the `self` type correct.
4. Add validation before state changes.
5. Add events if the question asks for notification/logging.
6. Write tests around the required behavior.

## Question Type Mapping

| If the question says | Use this |
| --- | --- |
| Store one value | Storage variable |
| Store user-specific values | `Map<ContractAddress, T>` |
| Initialize contract | `#[constructor]` |
| Read without changing state | `self: @ContractState` |
| Modify state | `ref self: ContractState` |
| Restrict to owner/admin | `get_caller_address()` + `assert` |
| Log/notify something happened | `#[event]` + `self.emit(...)` |
| Call another contract | Interface + dispatcher |
| Reuse contract logic | Component |
| Test contract behavior | Starknet Foundry `snforge` |
| Create token/NFT behavior | OpenZeppelin Cairo contracts/components |

## Core Cairo Syntax

### Variables

```rust
let x = 5;
let mut y = 10;
y = y + 1;
```

Use `mut` only when the local variable itself changes.

### Common Types

```rust
let a: felt252 = 'hello';
let b: u32 = 10;
let c: u64 = 100;
let d: bool = true;
```

In Starknet contracts, common types include:

```rust
use starknet::ContractAddress;
```

### Functions

```rust
fn add(a: u32, b: u32) -> u32 {
    a + b
}
```

The last expression without `;` is returned.

### Structs

```rust
#[derive(Drop, Serde)]
struct Student {
    id: u32,
    score: u32,
}
```

Common derives:

```rust
#[derive(Drop)]
#[derive(Copy, Drop)]
#[derive(Drop, Serde)]
```

Use `Copy` when the type can be cheaply copied. Use `Drop` when values can be discarded at the end of scope.

### Enums

```rust
enum Status {
    Pending,
    Approved,
    Rejected,
}
```

Pattern match:

```rust
match status {
    Status::Pending => 0,
    Status::Approved => 1,
    Status::Rejected => 2,
}
```

### Option

Use `Option<T>` when a value may or may not exist.

```rust
fn find_score(exists: bool) -> Option<u32> {
    if exists {
        Option::Some(90)
    } else {
        Option::None
    }
}
```

Match it:

```rust
match maybe_score {
    Option::Some(score) => score,
    Option::None => 0,
}
```

### Result

Use `Result<T, E>` when something can succeed or fail.

```rust
fn divide(a: u32, b: u32) -> Result<u32, felt252> {
    if b == 0 {
        Result::Err('divide by zero')
    } else {
        Result::Ok(a / b)
    }
}
```

### Arrays

```rust
let mut arr = ArrayTrait::new();
arr.append(10);
arr.append(20);

let first = arr.pop_front();
```

`pop_front()` returns an `Option<T>`.

### Snapshots

`@T` means a snapshot/read-only view of a value.

```rust
fn read_student(student: @Student) -> u32 {
    student.score
}
```

In contracts, read-only functions usually use:

```rust
self: @ContractState
```

### Mutable References

Use `ref` when the function needs to mutate state.

```rust
fn update(ref self: ContractState) {
    // can write storage
}
```

## Starknet Contract Anatomy

Basic shape:

```rust
#[starknet::interface]
trait IMyContract<TContractState> {
    fn get_value(self: @TContractState) -> u32;
    fn set_value(ref self: TContractState, value: u32);
}

#[starknet::contract]
mod my_contract {
    #[storage]
    struct Storage {
        value: u32,
    }

    #[constructor]
    fn constructor(ref self: ContractState, initial_value: u32) {
        self.value.write(initial_value);
    }

    #[abi(embed_v0)]
    impl MyContractImpl of super::IMyContract<ContractState> {
        fn get_value(self: @ContractState) -> u32 {
            self.value.read()
        }

        fn set_value(ref self: ContractState, value: u32) {
            self.value.write(value);
        }
    }
}
```

Important attributes:

```rust
#[starknet::interface]
#[starknet::contract]
#[storage]
#[constructor]
#[abi(embed_v0)]
#[event]
```

## Storage

### Single Storage Value

```rust
#[storage]
struct Storage {
    count: u32,
}
```

Read:

```rust
let count = self.count.read();
```

Write:

```rust
self.count.write(count + 1);
```

### Storage Map

Use a map when storing a value per user/id.

```rust
use starknet::ContractAddress;
use starknet::storage::{
    Map, StorageMapReadAccess, StorageMapWriteAccess,
};

#[storage]
struct Storage {
    balances: Map<ContractAddress, u256>,
}
```

Read:

```rust
let balance = self.balances.read(user);
```

Write:

```rust
self.balances.write(user, new_balance);
```

### Nested Maps

Useful for allowances, votes, permissions, or user-to-item data.

```rust
use starknet::ContractAddress;
use starknet::storage::{
    Map, StoragePathEntry, StorageMapReadAccess, StorageMapWriteAccess,
};

#[storage]
struct Storage {
    allowances: Map<(ContractAddress, ContractAddress), u256>,
}
```

Read/write:

```rust
let amount = self.allowances.read((owner, spender));
self.allowances.write((owner, spender), amount);
```

## Constructors

A constructor runs once when the contract is deployed.

```rust
#[constructor]
fn constructor(ref self: ContractState, owner: ContractAddress) {
    self.owner.write(owner);
}
```

Use constructors to set:

- owner/admin
- token name/symbol
- initial supply
- config values
- initial counter/registry value

## View And External Functions

Read-only:

```rust
fn get_score(self: @ContractState, student: ContractAddress) -> u32 {
    self.scores.read(student)
}
```

State-changing:

```rust
fn set_score(ref self: ContractState, student: ContractAddress, score: u32) {
    self.scores.write(student, score);
}
```

Rule:

- Use `self: @ContractState` to read.
- Use `ref self: ContractState` to write.

## Access Control

Most advanced contracts need permission checks.

```rust
use starknet::ContractAddress;
use starknet::get_caller_address;
```

Storage:

```rust
#[storage]
struct Storage {
    owner: ContractAddress,
}
```

Constructor:

```rust
#[constructor]
fn constructor(ref self: ContractState, owner: ContractAddress) {
    self.owner.write(owner);
}
```

Check:

```rust
fn assert_only_owner(self: @ContractState) {
    let caller = get_caller_address();
    assert(caller == self.owner.read(), 'not owner');
}
```

Use in function:

```rust
fn admin_action(ref self: ContractState) {
    let caller = get_caller_address();
    assert(caller == self.owner.read(), 'not owner');

    // privileged logic
}
```

## Events

Use events when the question says:

- emit
- log
- notify
- record when an action happens
- frontend should track changes

Pattern:

```rust
#[event]
#[derive(Drop, starknet::Event)]
enum Event {
    ScoreUpdated: ScoreUpdated,
}

#[derive(Drop, starknet::Event)]
struct ScoreUpdated {
    student: ContractAddress,
    score: u32,
}
```

Emit:

```rust
self.emit(ScoreUpdated { student, score });
```

Full example:

```rust
use starknet::ContractAddress;

#[event]
#[derive(Drop, starknet::Event)]
enum Event {
    ScoreUpdated: ScoreUpdated,
}

#[derive(Drop, starknet::Event)]
struct ScoreUpdated {
    student: ContractAddress,
    score: u32,
}
```

## Complete Advanced Contract: Student Registry

This contract includes owner access, a map, events, constructor, view functions, and state-changing functions.

```rust
use starknet::ContractAddress;

#[starknet::interface]
trait IStudentRegistry<TContractState> {
    fn register_score(ref self: TContractState, student: ContractAddress, score: u32);
    fn get_score(self: @TContractState, student: ContractAddress) -> u32;
    fn reset_score(ref self: TContractState, student: ContractAddress);
    fn get_owner(self: @TContractState) -> ContractAddress;
}

#[starknet::contract]
mod student_registry {
    use starknet::ContractAddress;
    use starknet::get_caller_address;
    use starknet::storage::{
        Map, StorageMapReadAccess, StorageMapWriteAccess,
    };

    #[storage]
    struct Storage {
        owner: ContractAddress,
        scores: Map<ContractAddress, u32>,
    }

    #[event]
    #[derive(Drop, starknet::Event)]
    enum Event {
        ScoreRegistered: ScoreRegistered,
        ScoreReset: ScoreReset,
    }

    #[derive(Drop, starknet::Event)]
    struct ScoreRegistered {
        student: ContractAddress,
        score: u32,
    }

    #[derive(Drop, starknet::Event)]
    struct ScoreReset {
        student: ContractAddress,
    }

    #[constructor]
    fn constructor(ref self: ContractState, owner: ContractAddress) {
        self.owner.write(owner);
    }

    #[abi(embed_v0)]
    impl StudentRegistryImpl of super::IStudentRegistry<ContractState> {
        fn register_score(ref self: ContractState, student: ContractAddress, score: u32) {
            let caller = get_caller_address();
            assert(caller == self.owner.read(), 'not owner');
            assert(score <= 100, 'invalid score');

            self.scores.write(student, score);
            self.emit(ScoreRegistered { student, score });
        }

        fn get_score(self: @ContractState, student: ContractAddress) -> u32 {
            self.scores.read(student)
        }

        fn reset_score(ref self: ContractState, student: ContractAddress) {
            let caller = get_caller_address();
            assert(caller == self.owner.read(), 'not owner');

            self.scores.write(student, 0);
            self.emit(ScoreReset { student });
        }

        fn get_owner(self: @ContractState) -> ContractAddress {
            self.owner.read()
        }
    }
}
```

## Token-Like Balance Contract Pattern

Useful for questions about balances, deposits, withdrawals, points, credits, or simple tokens.

```rust
use starknet::ContractAddress;

#[starknet::interface]
trait IPoints<TContractState> {
    fn mint(ref self: TContractState, to: ContractAddress, amount: u256);
    fn transfer(ref self: TContractState, to: ContractAddress, amount: u256);
    fn balance_of(self: @TContractState, user: ContractAddress) -> u256;
}

#[starknet::contract]
mod points {
    use starknet::ContractAddress;
    use starknet::get_caller_address;
    use starknet::storage::{
        Map, StorageMapReadAccess, StorageMapWriteAccess,
    };

    #[storage]
    struct Storage {
        owner: ContractAddress,
        balances: Map<ContractAddress, u256>,
    }

    #[constructor]
    fn constructor(ref self: ContractState, owner: ContractAddress) {
        self.owner.write(owner);
    }

    #[abi(embed_v0)]
    impl PointsImpl of super::IPoints<ContractState> {
        fn mint(ref self: ContractState, to: ContractAddress, amount: u256) {
            let caller = get_caller_address();
            assert(caller == self.owner.read(), 'not owner');

            let current = self.balances.read(to);
            self.balances.write(to, current + amount);
        }

        fn transfer(ref self: ContractState, to: ContractAddress, amount: u256) {
            let caller = get_caller_address();
            let sender_balance = self.balances.read(caller);
            assert(sender_balance >= amount, 'insufficient');

            let receiver_balance = self.balances.read(to);
            self.balances.write(caller, sender_balance - amount);
            self.balances.write(to, receiver_balance + amount);
        }

        fn balance_of(self: @ContractState, user: ContractAddress) -> u256 {
            self.balances.read(user)
        }
    }
}
```

## Voting Contract Pattern

Useful for voting, polls, approvals, elections, proposals, and one-user-one-action questions.

```rust
use starknet::ContractAddress;

#[starknet::interface]
trait IVoting<TContractState> {
    fn vote(ref self: TContractState, proposal_id: u32);
    fn get_votes(self: @TContractState, proposal_id: u32) -> u32;
    fn has_voted(self: @TContractState, voter: ContractAddress) -> bool;
}

#[starknet::contract]
mod voting {
    use starknet::ContractAddress;
    use starknet::get_caller_address;
    use starknet::storage::{
        Map, StorageMapReadAccess, StorageMapWriteAccess,
    };

    #[storage]
    struct Storage {
        proposal_votes: Map<u32, u32>,
        voted: Map<ContractAddress, bool>,
    }

    #[abi(embed_v0)]
    impl VotingImpl of super::IVoting<ContractState> {
        fn vote(ref self: ContractState, proposal_id: u32) {
            let caller = get_caller_address();
            assert(!self.voted.read(caller), 'already voted');

            let current_votes = self.proposal_votes.read(proposal_id);
            self.proposal_votes.write(proposal_id, current_votes + 1);
            self.voted.write(caller, true);
        }

        fn get_votes(self: @ContractState, proposal_id: u32) -> u32 {
            self.proposal_votes.read(proposal_id)
        }

        fn has_voted(self: @ContractState, voter: ContractAddress) -> bool {
            self.voted.read(voter)
        }
    }
}
```

## Escrow Pattern

Useful for marketplace, locked funds, buyer/seller, release/refund, or payment questions.

Core state:

```rust
#[derive(Copy, Drop, Serde)]
enum EscrowStatus {
    Created,
    Funded,
    Released,
    Refunded,
}
```

Storage:

```rust
#[storage]
struct Storage {
    buyer: ContractAddress,
    seller: ContractAddress,
    amount: u256,
    status: EscrowStatus,
}
```

Checks:

```rust
let caller = get_caller_address();
assert(caller == self.buyer.read(), 'not buyer');
assert(self.status.read() == EscrowStatus::Funded, 'not funded');
```

Important logic:

- Buyer funds escrow.
- Buyer can release to seller.
- Admin or buyer may refund depending on requirements.
- Always check caller and status before updating state.

## Calling Another Contract

If the question says “interact with another contract”, use an interface and dispatcher.

Interface:

```rust
#[starknet::interface]
trait IExternalCounter<TContractState> {
    fn get_counter(self: @TContractState) -> u32;
    fn increase_counter(ref self: TContractState);
}
```

Use dispatcher:

```rust
use starknet::ContractAddress;
use super::IExternalCounterDispatcher;
use super::IExternalCounterDispatcherTrait;

fn call_counter(ref self: ContractState, counter_address: ContractAddress) {
    let dispatcher = IExternalCounterDispatcher { contract_address: counter_address };
    dispatcher.increase_counter();
}
```

When you need a return value:

```rust
let value = dispatcher.get_counter();
```

## Components

Components are reusable pieces of contract logic. OpenZeppelin Cairo uses components for things like Ownable, ERC20, and ERC721.

You will see patterns like:

```rust
component!(path: OwnableComponent, storage: ownable, event: OwnableEvent);
```

Storage often includes:

```rust
#[substorage(v0)]
ownable: OwnableComponent::Storage,
```

Events often include:

```rust
OwnableEvent: OwnableComponent::Event,
```

Use components when:

- the question asks for standard ownership
- the question asks for ERC20/ERC721
- the question gives OpenZeppelin imports
- the question says “use Ownable”

For a class test, if components feel too heavy, manual owner checks with `get_caller_address()` are often easier unless OpenZeppelin is required.

## Testing With Starknet Foundry

Basic Cairo test:

```rust
#[test]
fn test_basic_math() {
    assert!(1 + 1 == 2, "bad math");
}
```

Contract tests usually follow this flow:

1. Declare contract.
2. Deploy contract.
3. Create dispatcher.
4. Call function.
5. Assert result.

Typical imports:

```rust
use snforge_std::{
    declare, ContractClassTrait, DeclareResultTrait,
};
```

Deployment pattern:

```rust
let contract = declare("ContractName").unwrap().contract_class();
let constructor_calldata = array![initial_value.into()];
let (contract_address, _) = contract.deploy(@constructor_calldata).unwrap();
```

Dispatcher pattern:

```rust
let dispatcher = ICounterDispatcher { contract_address };
let value = dispatcher.get_counter();
assert!(value == 10, "wrong value");
```

Caller spoofing is useful for access control tests. Search the Starknet Foundry docs for:

```text
start_cheat_caller_address
stop_cheat_caller_address
```

## Common Imports

Contract addresses:

```rust
use starknet::ContractAddress;
```

Caller:

```rust
use starknet::get_caller_address;
```

Storage map:

```rust
use starknet::storage::{
    Map, StorageMapReadAccess, StorageMapWriteAccess,
};
```

Dispatcher imports are generated from interfaces:

```rust
use super::INameDispatcher;
use super::INameDispatcherTrait;
```

## Common Errors And Fixes

### Function Writes Storage But Uses Snapshot Self

Wrong:

```rust
fn update(self: @ContractState) {
    self.value.write(10);
}
```

Correct:

```rust
fn update(ref self: ContractState) {
    self.value.write(10);
}
```

### Function Only Reads But Uses Mutable Self

This may compile, but it is not ideal.

```rust
fn get(ref self: ContractState) -> u32 {
    self.value.read()
}
```

Better:

```rust
fn get(self: @ContractState) -> u32 {
    self.value.read()
}
```

### Missing Map Imports

If `.read(key)` or `.write(key, value)` fails on a map, check imports:

```rust
use starknet::storage::{
    Map, StorageMapReadAccess, StorageMapWriteAccess,
};
```

### Missing Event Derive

Events need Starknet event derive:

```rust
#[derive(Drop, starknet::Event)]
```

### Interface Name Mismatch

If tests expect a specific interface, use the exact name:

```rust
trait ICounter<TContractState>
```

Not:

```rust
trait CounterInterface<TContractState>
```

### Contract Name Mismatch

Tests may declare by contract name. Match the required module/contract name exactly.

## Security Checklist

Before writing state:

1. Is the caller allowed?
2. Is the input valid?
3. Is the current state valid for this action?
4. Could the same user perform this twice?
5. Should an event be emitted?

Common checks:

```rust
assert(amount > 0, 'zero amount');
assert(caller == self.owner.read(), 'not owner');
assert(!self.used.read(caller), 'already used');
assert(balance >= amount, 'insufficient');
```

## Advanced Exam Practice Prompts

Practice building these without looking first, then check docs when stuck.

### Prompt 1: Owner Registry

Build a registry where only the owner can assign a score to a user. Anyone can read a score. Emit an event when a score changes.

Needs:

- `owner: ContractAddress`
- `scores: Map<ContractAddress, u32>`
- constructor
- owner check
- event

### Prompt 2: Voting

Build a voting contract where each address can vote once. Store votes per proposal id.

Needs:

- `proposal_votes: Map<u32, u32>`
- `voted: Map<ContractAddress, bool>`
- `get_caller_address()`
- duplicate vote check

### Prompt 3: Simple Points Token

Build a points contract where owner can mint points and users can transfer points.

Needs:

- `balances: Map<ContractAddress, u256>`
- owner check for mint
- balance check for transfer

### Prompt 4: Marketplace Listing

Build a listing contract where an owner can list an item with a price, update price, and mark it sold.

Needs:

- item struct or multiple maps
- owner check
- status check
- event on listing/sold

### Prompt 5: Cross-Contract Call

Build a contract that calls another contract's `get_value()` function and stores the returned value.

Needs:

- external interface
- dispatcher
- storage write

## Fast Exam Build Order

When the question asks you to create a contract, build in this order:

1. Interface trait.
2. Contract module.
3. Imports.
4. Storage.
5. Events.
6. Constructor.
7. Implementation block.
8. View functions.
9. State-changing functions.
10. Tests.

This order keeps the structure clean and reduces syntax mistakes.

## Minimal Contract Template

```rust
use starknet::ContractAddress;

#[starknet::interface]
trait ITemplate<TContractState> {
    fn get_value(self: @TContractState) -> u32;
    fn set_value(ref self: TContractState, value: u32);
}

#[starknet::contract]
mod template {
    use starknet::ContractAddress;
    use starknet::get_caller_address;

    #[storage]
    struct Storage {
        owner: ContractAddress,
        value: u32,
    }

    #[event]
    #[derive(Drop, starknet::Event)]
    enum Event {
        ValueChanged: ValueChanged,
    }

    #[derive(Drop, starknet::Event)]
    struct ValueChanged {
        value: u32,
    }

    #[constructor]
    fn constructor(ref self: ContractState, owner: ContractAddress, initial_value: u32) {
        self.owner.write(owner);
        self.value.write(initial_value);
    }

    #[abi(embed_v0)]
    impl TemplateImpl of super::ITemplate<ContractState> {
        fn get_value(self: @ContractState) -> u32 {
            self.value.read()
        }

        fn set_value(ref self: ContractState, value: u32) {
            let caller = get_caller_address();
            assert(caller == self.owner.read(), 'not owner');

            self.value.write(value);
            self.emit(ValueChanged { value });
        }
    }
}
```

## Autonomous Starknet Agent Session

This section documents a practical pattern for building an autonomous AI agent in Cairo on Starknet.

### System Overview

A robust agent has two layers:

1. Offchain decision layer where AI plans actions.
2. Onchain execution layer where Cairo enforces policy.

Core rule: AI decides, contract enforces.

### Trusted Flow

1. User submits an objective.
2. Offchain policy engine validates risk constraints.
3. Trusted signer approves action payload.
4. Agent contract verifies signer, nonce, and permissions.
5. Contract executes and emits audit events.

### Recommended Storage

```rust
#[storage]
struct Storage {
    owner: ContractAddress,
    trusted_signer: ContractAddress,
    nonce: u64,
    paused: bool,
    allowed_targets: Map<ContractAddress, bool>,
    allowed_selectors: Map<felt252, bool>,
    max_actions_per_tx: u32,
}
```

### Interface Pattern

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

    fn pause(ref self: TContractState, value: bool);
    fn get_nonce(self: @TContractState) -> u64;
}
```

### Execution Guard Order

Use this validation order in execute_plan:

1. Pause check
2. Target allowlist check
3. Selector allowlist check
4. Nonce equality check
5. Trusted signer caller check

Then execute, increment nonce, and emit PlanExecuted event.

### Event Design

```rust
#[event]
#[derive(Drop, starknet::Event)]
enum Event {
    PlanExecuted: PlanExecuted,
    PolicyUpdated: PolicyUpdated,
}

#[derive(Drop, starknet::Event)]
struct PlanExecuted {
    plan_id: felt252,
    nonce: u64,
    target: ContractAddress,
    selector: felt252,
}
```

### Security Invariants

- Nonce is single-use and strictly increasing.
- Non-owner cannot update policy or pause state.
- Blocked target or selector always fails.
- Paused mode stops execution paths.

### Starknet Foundry Test Matrix

1. Trusted signer executes valid plan.
2. Reused nonce fails.
3. Non-trusted caller fails.
4. Blocked target fails.
5. Blocked selector fails.
6. Paused contract fails.
7. Non-owner policy update fails.

### Exam Answer Blueprint

1. Explain offchain and onchain split.
2. Show secure storage model.
3. Implement guarded execute_plan.
4. Add admin policy functions.
5. Add events and replay-protection tests.

This format reads like Starknet agent docs and demonstrates security-first contract design.

## What To Memorize

Memorize these, because they appear everywhere:

```rust
#[starknet::contract]
mod name {
    #[storage]
    struct Storage {}
}
```

```rust
#[constructor]
fn constructor(ref self: ContractState) {}
```

```rust
#[abi(embed_v0)]
impl ImplName of super::IName<ContractState> {}
```

```rust
fn read(self: @ContractState) -> u32 {}
fn write(ref self: ContractState) {}
```

```rust
let caller = get_caller_address();
assert(caller == self.owner.read(), 'not owner');
```

```rust
self.map.read(key);
self.map.write(key, value);
```

```rust
self.emit(EventName { field });
```

If you know these patterns well, you can adapt them to most contract questions.
