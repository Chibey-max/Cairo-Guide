# Cairo And Starknet Cheat Sheet

Use this when you need the quickest possible reminder during practice.

## Project Commands

```bash
scarb build
scarb test
snforge test
```

## File Structure

```text
Scarb.toml
src/lib.cairo
src/my_contract.cairo
tests/test_my_contract.cairo
```

In `src/lib.cairo`:

```rust
pub mod my_contract;
```

## Contract Skeleton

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

## Self Types

| Purpose | Use |
| --- | --- |
| Read storage only | `self: @ContractState` |
| Write storage | `ref self: ContractState` |
| Interface read function | `self: @TContractState` |
| Interface write function | `ref self: TContractState` |

## Common Imports

```rust
use starknet::ContractAddress;
use starknet::get_caller_address;
```

Storage map:

```rust
use starknet::storage::{
    Map, StorageMapReadAccess, StorageMapWriteAccess,
};
```

Dispatcher:

```rust
use super::INameDispatcher;
use super::INameDispatcherTrait;
```

Testing:

```rust
use snforge_std::{
    declare, ContractClassTrait, DeclareResultTrait,
};
```

## Storage

Single value:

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

Map:

```rust
#[storage]
struct Storage {
    balances: Map<ContractAddress, u256>,
}
```

Read map:

```rust
let balance = self.balances.read(user);
```

Write map:

```rust
self.balances.write(user, new_balance);
```

Tuple key map:

```rust
allowances: Map<(ContractAddress, ContractAddress), u256>,
```

```rust
self.allowances.read((owner, spender));
self.allowances.write((owner, spender), amount);
```

## Constructor

```rust
#[constructor]
fn constructor(ref self: ContractState, owner: ContractAddress) {
    self.owner.write(owner);
}
```

## Owner Check

```rust
let caller = get_caller_address();
assert(caller == self.owner.read(), 'not owner');
```

Full owner storage:

```rust
#[storage]
struct Storage {
    owner: ContractAddress,
}
```

## Common Assertions

```rust
assert(amount > 0, 'zero amount');
assert(balance >= amount, 'insufficient');
assert(caller == self.owner.read(), 'not owner');
assert(!self.voted.read(caller), 'already voted');
assert(score <= 100, 'invalid score');
```

## Events

```rust
#[event]
#[derive(Drop, starknet::Event)]
enum Event {
    ValueChanged: ValueChanged,
}

#[derive(Drop, starknet::Event)]
struct ValueChanged {
    value: u32,
}
```

Emit:

```rust
self.emit(ValueChanged { value });
```

Event with address:

```rust
#[derive(Drop, starknet::Event)]
struct Transfer {
    from: ContractAddress,
    to: ContractAddress,
    amount: u256,
}
```

```rust
self.emit(Transfer { from, to, amount });
```

## Read Function

```rust
fn get_score(self: @ContractState, student: ContractAddress) -> u32 {
    self.scores.read(student)
}
```

## Write Function

```rust
fn set_score(ref self: ContractState, student: ContractAddress, score: u32) {
    self.scores.write(student, score);
}
```

## Admin Write Function

```rust
fn set_score(ref self: ContractState, student: ContractAddress, score: u32) {
    let caller = get_caller_address();
    assert(caller == self.owner.read(), 'not owner');
    assert(score <= 100, 'invalid score');

    self.scores.write(student, score);
}
```

## Transfer Pattern

```rust
fn transfer(ref self: ContractState, to: ContractAddress, amount: u256) {
    let caller = get_caller_address();
    let sender_balance = self.balances.read(caller);
    assert(sender_balance >= amount, 'insufficient');

    let receiver_balance = self.balances.read(to);
    self.balances.write(caller, sender_balance - amount);
    self.balances.write(to, receiver_balance + amount);
}
```

## Mint Pattern

```rust
fn mint(ref self: ContractState, to: ContractAddress, amount: u256) {
    let caller = get_caller_address();
    assert(caller == self.owner.read(), 'not owner');

    let current = self.balances.read(to);
    self.balances.write(to, current + amount);
}
```

## Voting Pattern

Storage:

```rust
proposal_votes: Map<u32, u32>,
voted: Map<ContractAddress, bool>,
```

Vote:

```rust
fn vote(ref self: ContractState, proposal_id: u32) {
    let caller = get_caller_address();
    assert(!self.voted.read(caller), 'already voted');

    let votes = self.proposal_votes.read(proposal_id);
    self.proposal_votes.write(proposal_id, votes + 1);
    self.voted.write(caller, true);
}
```

## Registry Pattern

Storage:

```rust
records: Map<ContractAddress, u32>,
```

Set:

```rust
self.records.write(user, value);
```

Get:

```rust
self.records.read(user)
```

## Enum Pattern

```rust
#[derive(Copy, Drop, Serde)]
enum Status {
    Pending,
    Active,
    Closed,
}
```

Storage:

```rust
status: Status,
```

Check:

```rust
assert(self.status.read() == Status::Active, 'not active');
```

Update:

```rust
self.status.write(Status::Closed);
```

## Struct Pattern

```rust
#[derive(Drop, Serde)]
struct Student {
    id: u32,
    score: u32,
}
```

Create:

```rust
let student = Student { id: 1, score: 90 };
```

## Array Pattern

```rust
let mut values = ArrayTrait::new();
values.append(10);
values.append(20);
```

Pop:

```rust
let item = values.pop_front();
```

Match option:

```rust
match item {
    Option::Some(value) => value,
    Option::None => 0,
}
```

## Match Pattern

```rust
match status {
    Status::Pending => 0,
    Status::Active => 1,
    Status::Closed => 2,
}
```

## Option Pattern

```rust
fn get_optional(flag: bool) -> Option<u32> {
    if flag {
        Option::Some(10)
    } else {
        Option::None
    }
}
```

## Result Pattern

```rust
fn safe_div(a: u32, b: u32) -> Result<u32, felt252> {
    if b == 0 {
        Result::Err('divide by zero')
    } else {
        Result::Ok(a / b)
    }
}
```

## Dispatcher Pattern

Interface:

```rust
#[starknet::interface]
trait IOther<TContractState> {
    fn get_value(self: @TContractState) -> u32;
    fn set_value(ref self: TContractState, value: u32);
}
```

Call:

```rust
let dispatcher = IOtherDispatcher { contract_address };
let value = dispatcher.get_value();
dispatcher.set_value(value + 1);
```

## Test Skeleton

```rust
#[test]
fn test_something() {
    assert!(1 == 1, "failed");
}
```

Contract deploy pattern:

```rust
let contract = declare("ContractName").unwrap().contract_class();
let constructor_calldata = array![10.into()];
let (contract_address, _) = contract.deploy(@constructor_calldata).unwrap();
```

Dispatcher in test:

```rust
let dispatcher = IMyContractDispatcher { contract_address };
let value = dispatcher.get_value();
assert!(value == 10, "wrong value");
```

## Autonomous Starknet Agent Quick Pattern

Use this when the prompt asks for an autonomous AI agent in Cairo.

Architecture split:

- Offchain AI service decides actions.
- Onchain Cairo contract enforces policy and executes approved plans.

Required storage:

```rust
owner: ContractAddress,
trusted_signer: ContractAddress,
nonce: u64,
paused: bool,
allowed_targets: Map<ContractAddress, bool>,
allowed_selectors: Map<felt252, bool>,
```

Execution checks in order:

1. Not paused
2. Target is allowlisted
3. Selector is allowlisted
4. Nonce equals current nonce
5. Caller equals trusted signer
6. Increment nonce and emit event

Must-have admin functions:

- Set target permission
- Set selector permission
- Pause and unpause

Must-have tests:

1. Trusted signer success
2. Replay fails
3. Unauthorized caller fails
4. Blocked target or selector fails
5. Pause blocks execution
6. Non-owner cannot change policy

## What The Question Says Vs What To Write

| Question asks for | Write |
| --- | --- |
| initialize value | `#[constructor]` |
| store data | `#[storage] struct Storage` |
| data per user | `Map<ContractAddress, T>` |
| owner/admin only | `get_caller_address()` + `assert` |
| read function | `self: @ContractState` |
| update function | `ref self: ContractState` |
| emit/log event | `#[event]` + `self.emit(...)` |
| prevent double action | `Map<ContractAddress, bool>` |
| balances | `Map<ContractAddress, u256>` |
| allowance/approval | `Map<(ContractAddress, ContractAddress), u256>` |
| status/stages | `enum Status` |
| call another contract | dispatcher |
| reusable standard behavior | component/OpenZeppelin |

## Build Order In An Exam

1. Write interface.
2. Write contract module.
3. Add imports.
4. Add storage.
5. Add constructor.
6. Add events.
7. Add implementation block.
8. Add read functions.
9. Add write functions.
10. Add access checks.
11. Add tests.

## Most Important Snippets To Memorize

```rust
#[starknet::contract]
mod name {
    #[storage]
    struct Storage {}
}
```

```rust
#[abi(embed_v0)]
impl NameImpl of super::IName<ContractState> {}
```

```rust
fn read(self: @ContractState) -> u32 {
    self.value.read()
}
```

```rust
fn write(ref self: ContractState, value: u32) {
    self.value.write(value);
}
```

```rust
let caller = get_caller_address();
assert(caller == self.owner.read(), 'not owner');
```

```rust
let current = self.map.read(key);
self.map.write(key, current + 1);
```

```rust
self.emit(EventName { field });
```

