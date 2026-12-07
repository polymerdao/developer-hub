---
sidebar_position: 4
sidebar_label: 'Proving EVM Events: Client Integration'
---

# Prover Application CPI Client Guide

This page shows the client side of [Proving EVM Events on Solana](./evmToSolanaProgram.md). The examples use Anchor's TypeScript client. `myProgram` is your program, with the `call_load_proof` and `call_validate_event` instructions from that guide.

## Setup

```tsx
import * as anchor from "@coral-xyz/anchor";
import { ComputeBudgetProgram, PublicKey } from "@solana/web3.js";

// Polymer Prover v1.0.4 on Solana mainnet
const POLYMER_PROVER_ID = new PublicKey("CdvSq48QUukYuMczgZAVNZrwcHNshBdtqrjW26sQiGPs");

// Polymer Prover publishes its IDL on-chain
const idl = await anchor.Program.fetchIdl(POLYMER_PROVER_ID, provider);
const polymerProver = new anchor.Program(idl, provider);

const authority = wallet.publicKey;
const [cachePDA] = PublicKey.findProgramAddressSync(
  [Buffer.from("cache"), authority.toBuffer()],
  POLYMER_PROVER_ID
);
const [resultPDA] = PublicKey.findProgramAddressSync(
  [Buffer.from("result"), authority.toBuffer()],
  POLYMER_PROVER_ID
);
const [internalPDA] = PublicKey.findProgramAddressSync(
  [Buffer.from("internal")],
  POLYMER_PROVER_ID
);
```

## 1. Create Accounts

Once per user, before the first proof. This creates the cache and result accounts. The authority pays the rent.

```tsx
await polymerProver.methods
  .createAccounts()
  .accounts({ authority })
  .rpc();
```

## 2. Load the Proof in Chunks

```tsx
// The API returns the proof base64-encoded
const proof = Buffer.from(base64EncodedProof, "base64");

const CHUNK_SIZE = 800; // Stays under Solana's transaction size limit
for (let start = 0; start < proof.length; start += CHUNK_SIZE) {
  await myProgram.methods
    .callLoadProof(proof.subarray(start, start + CHUNK_SIZE))
    .accounts({
      authority,
      cacheAccount: cachePDA,
    })
    .rpc();
}
```

Send the chunks in order and wait for each one to confirm. If loading stops halfway, clear the cache and start again:

```tsx
await polymerProver.methods
  .clearProofCache()
  .accounts({ authority })
  .rpc();
```

## 3. Validate

```tsx
await myProgram.methods
  .callValidateEvent()
  .preInstructions([
    ComputeBudgetProgram.setComputeUnitLimit({ units: 1_000_000 }),
  ])
  .accounts({
    authority,
    cacheAccount: cachePDA,
    resultAccount: resultPDA,
    internal: internalPDA,
  })
  .rpc();
```

Validation clears the cache, so the accounts are ready for the next proof.

## 4. Close Accounts (Optional)

Closes the cache and result accounts and returns the rent to the authority.

```tsx
await polymerProver.methods
  .closeAccounts()
  .accounts({ authority })
  .rpc();
```

## Common Errors

| Error | Cause | Resolution |
| --- | --- | --- |
| `Transaction too large` | Chunk too large | Use smaller chunks (800 bytes works) |
| `Block height exceeded` | The transaction's blockhash expired before it landed | Send it again with a fresh blockhash |
| `AccountNotInitialized` | The cache or result account does not exist | Call `create_accounts` first |
| `already in use` on `create_accounts` | The accounts already exist | Skip this step |
| `Exceeded compute units` | Compute limit too low | Raise the compute unit limit on the validate transaction |
| `is_valid` is `false` | The proof failed validation | Read `error_message` in the result account. If the proof was loaded only partly or twice, clear the cache and load it again |

## PDA Reference

| Account | Seeds | Notes |
| --- | --- | --- |
| Cache | `[b"cache", authority]` | Created by `create_accounts`. Holds up to 3,000 bytes of proof |
| Result | `[b"result", authority]` | Created by `create_accounts`. Holds the last validation result |
| Internal | `[b"internal"]` | Global. Already initialized by Polymer |
