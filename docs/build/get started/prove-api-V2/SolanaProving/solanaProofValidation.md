---
sidebar_position: 2
sidebar_label: 'Solana Prover Validation'
---

# Proving Solana Logs on EVM

Once you have the proof, you can verify it on any EVM chain that has the Polymer validator contract deployed.

## EVM Prover Contract Interface 

The Polymer validator contract has a method to verify Solana logs:

```solidity
function validateSolLogs(bytes calldata proof)
    external
    view
    returns (uint32 chainId, bytes32 programID, string[] memory logMessages)

```

**Parameters:**

- `proof`: The base64-encoded proof converted to hex format (`0x` prefixed)

**Returns:**

- `chainId`: Source chain ID (2 for Solana)
- `programID`: Your Solana program ID (converted to **bytes32/hex format**)
    - **Program ID Format**: Your Solana program ID will be returned as a hex value (bytes32), not in Base58 format.
    - This is added for consistency in prover contract interfaces for EVM and Solana.
- `logMessages`: The proven log messages that had the "Prove:" prefix
    - The `Prove: program: <id>,` part is removed. What is left is the text your program logged after it.
    - A proof covers the messages joined together, not how they are split. Join them before you use them. See [Verifying the Message on EVM](https://docs.polymerlabs.org/docs/build/get%20started/prove-api-V2/SolanaProving/solanaEVMProving#verifying-the-message-on-evm).

:::warning Critical Security Check
The number of entries in `logMessages` and where each entry starts and ends are **not** covered by the proof. Whoever submits the proof can split the same text differently, for example cut one real message into several, and `validateSolLogs` still returns success.

Do not read `logMessages` entry by entry, and do not skip entries you do not recognise and use the rest. Join all entries, require the exact expected length, and compare the joined text with the hash of values your contract already has. If your contract does anything else with `logMessages`, review it now.
:::

## Log Format and Checking

**Solana Log Format:**

```rust
// hash = keccak256(keccak256(key) ‖ keccak256(value) ‖ nonce as 8 bytes)
msg!("Prove: program: {}, {}", ctx.program_id, STANDARD.encode(hash.0));
// Output for key "solana", value "hello", nonce 3:
// "Prove: program: J8T7..., uUr2iaBM2PvOrtKuwvUe8y6eT10qpEV2INHxJg2VUGI="
```

**After Polymer Processing (prefix and program ID removed):**

```
"uUr2iaBM2PvOrtKuwvUe8y6eT10qpEV2INHxJg2VUGI="
```

**EVM Check:**

```solidity
// The contract is given key, value and nonce by the caller, and checks them against the proven hash.
bytes32 expected = keccak256(abi.encodePacked(keccak256(bytes(key)), keccak256(bytes(value)), nonce));
require(
    keccak256(joined) == keccak256(bytes(Base64.encode(abi.encodePacked(expected)))),
    "Values do not match the proof"
);
```

## Example Transaction Flow

1. **Emit a log on Solana**
    - Your program ID: `J8T7Dg51zWifVfd4H4G61AaVtmW7GqegHx3h7a59hKSa`
    - Your values: key `solana`, value `hello`, nonce `3`
    - Your emitted log: `Prove: program: J8T7Dg51zWifVfd4H4G61AaVtmW7GqegHx3h7a59hKSa, uUr2iaBM2PvOrtKuwvUe8y6eT10qpEV2INHxJg2VUGI=`
2. **Request a proof from Polymer API**
    - A job ID is returned
    - Proof data (base64 encoded) is returned when the job is complete
3. **Verify proof on EVM chain**
    - Prover contract: see [contract info](https://docs.polymerlabs.org/docs/build/start/) for the address on your chain
    - **Verification Results:**
        - Source Chain ID: `2`
        - Program ID (hex): `0xfe7f434fab7a0492fd8f969a0a7a20a136bcbc3d3730791e6340af32ecbb1cd3`
        - Verified Log Message: `uUr2iaBM2PvOrtKuwvUe8y6eT10qpEV2INHxJg2VUGI=`
4. **Give the values to your contract**
    - Call it with the proof and key `solana`, value `hello`, nonce `3`. It accepts them because their hash matches the verified message.

## Example Verification Implementation

The contract checks the chain, the program ID, the exact message length and the hash of the values, then applies replay protection:

```solidity
import {Base64} from "@openzeppelin/contracts/utils/Base64.sol";

interface IPolymerValidator {
    function validateSolLogs(bytes calldata proof)
        external
        view
        returns (uint32 chainId, bytes32 programID, string[] memory logMessages);
}

contract SolanaKeyValueVerifier {
    IPolymerValidator public immutable polymerValidator;

    // Your Solana program ID in Polymer's bytes32 format
    bytes32 public immutable trustedProgramId;

    mapping(uint64 => bool) public usedNonces;

    event ValueSet(string key, string value, uint64 nonce);

    constructor(address _polymerValidator, bytes32 _trustedProgramId) {
        polymerValidator = IPolymerValidator(_polymerValidator);
        trustedProgramId = _trustedProgramId;
    }

    function setValue(bytes calldata proof, string calldata key, string calldata value, uint64 nonce) external {
        // Get validation results from Polymer
        (uint32 chainId, bytes32 returnedProgramID, string[] memory logMessages) =
            polymerValidator.validateSolLogs(proof);

        // Step 1: Verify chain ID is Solana
        require(chainId == 2, "Must be from Solana");

        // Step 2: Verify returned program ID is trusted
        require(returnedProgramID == trustedProgramId, "Untrusted program ID");

        // Step 3: Join the messages. The joined text is what the proof covers.
        bytes memory joined;
        for (uint256 i = 0; i < logMessages.length; i++) {
            joined = bytes.concat(joined, bytes(logMessages[i]));
        }

        // Step 4: Exactly one message: the base64 text of a 32-byte hash
        require(joined.length == 44, "Unexpected message length");

        // Step 5: Compare with the hash of the values we were given
        bytes32 expected = keccak256(abi.encodePacked(keccak256(bytes(key)), keccak256(bytes(value)), nonce));
        require(
            keccak256(joined) == keccak256(bytes(Base64.encode(abi.encodePacked(expected)))),
            "Values do not match the proof"
        );

        // Step 6: Replay protection
        require(!usedNonces[nonce], "Nonce already used");
        usedNonces[nonce] = true;

        emit ValueSet(key, value, nonce);
    }
}
```

If the proof and the values arrive in separate calls, see [Proving First, Values Later](https://docs.polymerlabs.org/docs/build/get%20started/prove-api-V2/SolanaProving/solanaEVMProving#proving-first-values-later).
