---
sidebar_position: 1
sidebar_label: 'Request Solana Proof'
---

# Generating a Solana Log Proof

After your transaction has been confirmed on Solana, you'll need to request a proof from Polymer's Prove API.

### Proof Request Endpoint

The Prove API follows a JSON-RPC format:

```
POST https://api.polymer.zone/v1/           (mainnet)
POST https://api.testnet.polymer.zone/v1/   (testnet)
```

### API Authentication

Include your API key in the request header:

```
Authorization: Bearer YOUR_API_KEY
```

### Proof Request Format

Here's the expected request format:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "proof_request",
  "params": [{
    "srcChainId": 2,
    "txSignature": "YOUR_SOLANA_TRANSACTION_SIGNATURE",
    "programID": "YOUR_SOLANA_PROGRAM_ID"
  }]
}
```

Parameters:

- `srcChainId`: 2 (representing Solana in Polymer's chain ID system)
- `txSignature`: The Solana transaction signature containing your log
- `programID`: Your Solana program ID that emitted the log (Base58 encoded)

### Proof Response and Polling

The initial response includes a job ID:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 167462
}
```

Poll for the proof using this job ID:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "proof_query",
  "params": [167462]
}
```

The response includes the proof when it is ready:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "status": "complete",
    "proof": "BASE64_ENCODED_PROOF_DATA"
  }
}
```

See [API Endpoints](../api-endpoints.mdx) for the full request and response format.
