---
sidebar_position: 3
sidebar_label: 'Proving EVM Events: Solana Program'
---

# Proving EVM Events on Solana

## Overview

Your Solana program validates an EVM event by calling the Polymer Prover program through Cross-Program Invocation (CPI). This guide matches Polymer Prover `v1.0.4`, deployed on Solana mainnet at `CdvSq48QUukYuMczgZAVNZrwcHNshBdtqrjW26sQiGPs`.

A proof is too large for one Solana transaction, so it is loaded in chunks and then validated. Polymer Prover keeps two accounts per user (the `authority`), both PDAs owned by Polymer Prover:

| Account | Seeds | Holds |
| --- | --- | --- |
| Cache | `[b"cache", authority]` | The proof while it is being loaded, up to 3,000 bytes |
| Result | `[b"result", authority]` | The result of the last validation |

The flow is:

1. **Create accounts** (once per user): `create_accounts` creates both accounts. The authority pays the rent.
2. **Load the proof**: `load_proof` adds a chunk to the cache. Call it once per chunk.
3. **Validate**: `validate_event` checks the proof, writes the result to the result account and clears the cache.
4. **Close accounts** (optional): `close_accounts` closes both accounts and returns the rent to the authority.

Steps 1 and 4 are called on Polymer Prover directly. Steps 2 and 3 can go through your program. See [Client Integration](./evmToSolanaClient.md) for the client side.

:::warning Critical Security Check
`validate_event` does not fail when the proof is invalid. It sets `is_valid` to `false` in the result account and returns success. Always check `is_valid`, and read the result in the same instruction, right after the CPI. The result account keeps the last result until the next validation.
:::

## Implementing the CPI

### 1. Add the Dependency

```toml
[dependencies]
anchor-lang = "0.31.1"
polymer-prover = { git = "https://github.com/polymerdao/solana-prover-contracts", tag = "v1.0.4", features = ["cpi"] }
```

### 2. Define the Accounts

```rust
use anchor_lang::prelude::*;
use polymer_prover::cpi::accounts::{LoadProof as PolymerLoadProof, ValidateEvent as PolymerValidateEvent};
use polymer_prover::program::PolymerProver;

#[derive(Accounts)]
pub struct CallLoadProof<'info> {
    /// CHECK: cache PDA, checked by Polymer Prover
    #[account(mut)]
    pub cache_account: AccountInfo<'info>,

    #[account(mut)]
    pub authority: Signer<'info>,

    pub system_program: Program<'info, System>,

    pub polymer_prover: Program<'info, PolymerProver>,
}

#[derive(Accounts)]
pub struct CallValidateEvent<'info> {
    /// CHECK: cache PDA, checked by Polymer Prover
    #[account(mut)]
    pub cache_account: AccountInfo<'info>,

    #[account(mut)]
    pub result_account: Account<'info, polymer_prover::ValidationResultAccount>,

    #[account(mut)]
    pub authority: Signer<'info>,

    pub system_program: Program<'info, System>,

    pub polymer_prover: Program<'info, PolymerProver>,

    /// CHECK: internal PDA, checked by Polymer Prover
    pub internal: UncheckedAccount<'info>,
}
```

`Program<'info, PolymerProver>` makes sure the CPI goes to Polymer Prover, and `Account<'info, polymer_prover::ValidationResultAccount>` makes sure the result account is owned by it.

### 3. Load the Proof

```rust
pub fn call_load_proof(ctx: Context<CallLoadProof>, proof_chunk: Vec<u8>) -> Result<()> {
    polymer_prover::cpi::load_proof(
        CpiContext::new(
            ctx.accounts.polymer_prover.to_account_info(),
            PolymerLoadProof {
                cache_account: ctx.accounts.cache_account.to_account_info(),
                authority: ctx.accounts.authority.to_account_info(),
            },
        ),
        proof_chunk,
    )
}
```

### 4. Validate the Event

```rust
// Set these for your own event
const EXPECTED_CHAIN_ID: u32 = 11155420;    // Source chain
const EXPECTED_EMITTER: [u8; 20] = [0; 20]; // Your source contract
const EVENT_SIGNATURE: [u8; 32] = [0; 32];  // keccak256 of your event signature, topics[0]
const EXPECTED_NUM_TOPICS: usize = 3;       // Signature + indexed parameters

pub fn call_validate_event(ctx: Context<CallValidateEvent>) -> Result<()> {
    polymer_prover::cpi::validate_event(CpiContext::new(
        ctx.accounts.polymer_prover.to_account_info(),
        PolymerValidateEvent {
            authority: ctx.accounts.authority.to_account_info(),
            cache_account: ctx.accounts.cache_account.to_account_info(),
            result_account: ctx.accounts.result_account.to_account_info(),
            internal: ctx.accounts.internal.to_account_info(),
        },
    ))?;

    // Read the result this call just wrote
    ctx.accounts.result_account.reload()?;
    let result = &ctx.accounts.result_account;

    // 1. The proof must be valid
    require!(result.is_valid, ErrorCode::InvalidProof);

    // 2. Source chain
    require!(result.chain_id == EXPECTED_CHAIN_ID, ErrorCode::WrongChain);

    // 3. Emitting contract
    require!(result.emitting_contract == EXPECTED_EMITTER, ErrorCode::WrongEmitter);

    // 4. Exact topics length, in bytes: 32 per topic
    require!(result.topics.len() == EXPECTED_NUM_TOPICS * 32, ErrorCode::WrongTopicsLength);

    // 5. Event signature
    require!(result.topics[..32] == EVENT_SIGNATURE, ErrorCode::WrongEventSignature);

    // Read your values from result.topics and result.unindexed_data,
    // add replay protection, then run your logic.
    Ok(())
}
```

The result account holds:

| Field | Type | Description |
| --- | --- | --- |
| `is_valid` | `bool` | Whether the proof is valid |
| `error_message` | `String` | Why the proof is not valid |
| `chain_id` | `u32` | Source chain ID |
| `emitting_contract` | `[u8; 20]` | Contract that emitted the event |
| `topics` | `Vec<u8>` | Event topics joined together, 32 bytes each, signature first |
| `unindexed_data` | `Vec<u8>` | ABI-encoded non-indexed parameters |

:::warning Critical Security Check
Run every check above, as in [Prover Integration](../decodingProverReturn.mdx). Always require the exact topics length for your event, never a minimum: `topics` is a byte array, so compare its length with the number of topics times 32. The emitting contract must also follow the rules on [what it may emit](../decodingProverReturn.mdx#3-source-emitting-contract-validation).
:::

:::warning Critical Security Check
Add replay protection using data from your event, for example a nonce, stored in an account your program owns. The same proof can be validated any number of times.
:::

### 5. Define Error Codes

```rust
#[error_code]
pub enum ErrorCode {
    #[msg("Proof is not valid")]
    InvalidProof,
    #[msg("Unexpected source chain")]
    WrongChain,
    #[msg("Unexpected emitting contract")]
    WrongEmitter,
    #[msg("Unexpected topics length")]
    WrongTopicsLength,
    #[msg("Unexpected event signature")]
    WrongEventSignature,
}
```

## Limits

- **Transaction size**: A Solana transaction is at most 1,232 bytes, so load the proof in chunks. Polymer's tests use chunks of 800 bytes.
- **Proof size**: The cache holds up to 3,000 bytes.
- **Compute**: Validation needs more than the default compute budget. Polymer's tests set a limit of 1,000,000 compute units.
