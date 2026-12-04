---
sidebar_position: 0
sidebar_label: 'Proving Solana Logs on EVM'
---

# Solana Logs Verification Requirements

This guide will walk you through the process of proving and verifying Solana program logs on EVM chains using Polymer's Prove API. By following these steps, you'll be able to emit logs on Solana and then cryptographically verify them on any EVM chain.

This Solana documentation section will follow this example: [solana-polymer-prover-cpi](https://github.com/dpbmaverick98/solana-polymer-prover-cpi/blob/main/programs/my_anchor_project/src/lib.rs)

### Overview

1. Emit a log message on Solana with a specific format
2. Generate a state proof using Polymer's API
3. Verify the proof on an EVM chain using Polymer's prover contract

:::warning Critical Security Check
A Solana proof covers the text of your program's `Prove:` messages joined together. It does **not** cover how many messages there are or where one ends and the next starts. Whoever submits the proof can change how `validateSolLogs` splits the text into `logMessages`, and the proof still validates.

Never treat one entry of `logMessages` as one message. Join them, check the exact length, and compare with values you already know, as in [Verifying the Message on EVM](#verifying-the-message-on-evm). If your contract reads `logMessages` entry by entry, or parses fields out of them, review it now.
:::

## Log Format Requirements

For logs to be properly recognized by Polymer, you must:

1. Use the `msg!` macro in your Solana program
2. Include the `Prove: program: {}` prefix in your log messages
3. Include the runtime program ID i.e `ctx.program_id` in your log messages.
4. Emit the log from the program that you want to validate
5. Give every provable message one fixed length. Logging a hash of your values, as below, is the recommended way. A fixed-size encoding (for example, always exactly 80 bytes as hex) also works. Never log text of varying length or text a caller chose.

Here's the required log format in Rust:

```rust
use anchor_lang::solana_program::keccak::hashv;
use base64::{engine::general_purpose::STANDARD, Engine};

// Inside your Solana program
pub fn log_key_value(ctx: Context<LogKeyValue>, key: String, value: String) -> Result<()> {
    // Update state
    let logger_account = &mut ctx.accounts.logger_account;
    logger_account.nonce += 1;

    // Get the actual runtime program ID
    let program_id = ctx.program_id;

    // Hash the values. Each text field is hashed on its own first, so the result is the same
    // as keccak256(abi.encodePacked(keccak256(key), keccak256(value), uint64(nonce))) in Solidity.
    let hash = hashv(&[
        &hashv(&[key.as_bytes()]).0,
        &hashv(&[value.as_bytes()]).0,
        &logger_account.nonce.to_be_bytes(),
    ]);

    // Emit properly formatted log with "Prove:" prefix and program ID.
    // The message is the hash in base64: always 44 characters.
    msg!("Prove: program: {}, {}",
         program_id,                    // ✅ Required: Runtime program ID
         STANDARD.encode(hash.0));

    // Optional: a normal log with the values, for whoever submits the proof. It is not proven.
    msg!("Key: {}, Value: {}, Nonce: {}", key, value, logger_account.nonce);

    Ok(())
}

```

**What goes in the hash:**

```rust
// Fixed-size values go in as bytes: an account (32 bytes) and two numbers (8 bytes each).
// Solidity: keccak256(abi.encodePacked(bytes32(user), uint64(amount), uint64(nonce)))
let hash = hashv(&[user.as_ref(), &amount.to_be_bytes(), &nonce.to_be_bytes()]);

// Text or data that varies in length is hashed on its own first.
// Solidity: keccak256(abi.encodePacked(keccak256(bytes(memo)), uint64(nonce)))
let hash = hashv(&[&hashv(&[memo.as_bytes()]).0, &nonce.to_be_bytes()]);

```

## Important Notes for Log Emission

- **Program Identity**: The logs must be emitted directly from the program you want to validate, not from a CPI call to another program.
- **Runtime Program ID**: Always use `ctx.program_id` in your logs - this provides unforgeable program attribution and cannot be spoofed by attackers.
- **Hash, Not Values**: The provable log carries only the hash. The EVM contract receives the values as normal arguments and checks them against it. This keeps the proof small and the check cheap, whatever the size of the values.
- **Caller Input**: Do not put text from a caller in a provable log. Hash it, as above.
- **One Destination Chain**: The same proof validates on every EVM chain where Polymer's prover is deployed. If your contract is deployed on more than one chain, put the destination chain ID among the hashed values, and on EVM use `block.chainid` when you compute the expected hash. Then a proof can only be used on the chain it was meant for.
- **Log Size**: Keep logs reasonably sized (< 500 bytes) to ensure they fit in the transaction receipt.
- **Multiple Logs**: You can emit multiple logs with the "Prove:" prefix in a single transaction, but this increases proof payload size. One provable log per transaction is simpler to verify. See [Verifying the Message on EVM](#verifying-the-message-on-evm).
- **Transaction Success**: Only logs from successful transactions can be proven.

:::info Security Note:
The runtime program ID proves which program emitted the messages. It does not prove where each message starts and ends: the fixed length and the check described in [Verifying the Message on EVM](#verifying-the-message-on-evm) do that.
:::

## Verifying the Message on EVM

A proof covers the messages of a transaction joined together. It does not cover where one message ends and the next one starts, or how many there are. Your EVM contract should not rely on how `validateSolLogs` returns them split.

On the EVM side:

1. **Join the messages.** Concatenate all returned `logMessages` in order. Do not rely on `logMessages.length` or on where each returned message ends.
2. **Check the exact length.** One message is 44 characters. Reject anything shorter or longer than what you expect.
3. **Compare with the hash of the values you were given.** Encode your own hash as base64 and compare the text. Nothing from the proof needs to be parsed.

```solidity
import {Base64} from "@openzeppelin/contracts/utils/Base64.sol";

function setValue(bytes calldata proof, string calldata key, string calldata value, uint64 nonce) external {
    (uint32 chainId, bytes32 programID, string[] memory logMessages) = prover.validateSolLogs(proof);
    require(chainId == 2, "Must be from Solana");
    require(programID == EXPECTED_PROGRAM_ID, "Untrusted program ID");

    // Join first. The joined text is what the proof covers.
    bytes memory joined;
    for (uint256 i = 0; i < logMessages.length; ++i) {
        joined = bytes.concat(joined, bytes(logMessages[i]));
    }

    // Exactly one message: the base64 text of a 32-byte hash.
    require(joined.length == 44, "Unexpected message length");

    // Same hash as the Solana program computed.
    bytes32 expected = keccak256(abi.encodePacked(keccak256(bytes(key)), keccak256(bytes(value)), nonce));
    require(
        keccak256(joined) == keccak256(bytes(Base64.encode(abi.encodePacked(expected)))),
        "Values do not match the proof"
    );

    // key, value and nonce are now proven. Add replay protection (for example on the nonce) before using them.
}
```

### Proving First, Values Later

The proof and the values do not have to arrive in the same call. The contract can store the proven hash first, and accept the values in a later call. This fits flows where one party submits proofs and another one claims with the values.

```solidity
mapping(bytes32 => bool) public proven;
mapping(bytes32 => bool) public used;

// Step 1: anyone submits the proof. No values are needed.
function prove(bytes calldata proof) external {
    (uint32 chainId, bytes32 programID, string[] memory logMessages) = prover.validateSolLogs(proof);
    require(chainId == 2, "Must be from Solana");
    require(programID == EXPECTED_PROGRAM_ID, "Untrusted program ID");

    bytes memory joined;
    for (uint256 i = 0; i < logMessages.length; ++i) {
        joined = bytes.concat(joined, bytes(logMessages[i]));
    }
    require(joined.length == 44, "Unexpected message length");

    // No values to compare with yet, so read the hash out of the message.
    bytes memory decoded = Base64.decode(string(joined));
    require(decoded.length == 32, "Unexpected message length");
    proven[bytes32(decoded)] = true;
}

// Step 2: later, the caller gives the values. They are accepted only if their hash was proven.
function setValue(string calldata key, string calldata value, uint64 nonce) external {
    bytes32 expected = keccak256(abi.encodePacked(keccak256(bytes(key)), keccak256(bytes(value)), nonce));
    require(proven[expected], "Values are not proven");
    require(!used[expected], "Already used");
    used[expected] = true;

    // key, value and nonce are now proven.
}
```

In both patterns the caller reads the values off-chain: from its own records, from the Solana transaction, or from the optional plain log.

If your program logs more than one provable message in a transaction, the joined text is 44 characters per message, in the order they were logged. Check each 44-character piece the same way. This works only if **every** provable message your program can log is exactly 44 characters. Require the joined length to be an exact multiple of 44 and reject the proof otherwise.

## What the Program ID Check Covers
Including the runtime program ID in your logs binds the messages to the program that emitted them:

- Log-level: Program ID embedded within the log message by the Solana runtime
- Request-level: Program ID specified in the proof request
- Validation-level: `programID` returned by the prover contract must be the program you trust

**What it covers:**
- `ctx.program_id` is provided by Solana's runtime and cannot be spoofed
- Even if an attacker deploys identical code, they get a different program address
- Another program, including one that calls yours through CPI, cannot produce messages that validate as yours

**What it does not cover:**
- How many messages there are, or where each one starts and ends. Use a fixed message length and join the messages before checking, as above.
- What the message means. Your contract still compares it with the values it was given.
- Replays, on the same chain or on another EVM chain. Use a nonce and include the destination chain ID in the hash.
