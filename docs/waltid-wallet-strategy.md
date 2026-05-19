# walt.id wallet strategy

AGenNext Agent-Wallet uses the walt.id wallet/community stack for wallet capabilities.

Reference:

```txt
https://docs.walt.id/community-stack/wallet/getting-started
```

## Decision

Wallet capabilities belong in `AGenNext/Agent-Wallet`.

Identity verification and trust contracts belong in `AGenNext/Agent-Identity`.

## Boundary

| Component | Responsibility |
|---|---|
| Agent-Wallet | Wallet UX, credential storage UX, presentation flows |
| Agent-Identity | DID, VC verification, approval verification, signed action claims |
| walt.id wallet | Wallet implementation foundation |
| Agent-Auth | Login/session auth |
| Agent-Runtime | Consumes verified identity/approval decisions |
| Agent-Chat | Presents user approval prompts |
| Agent-Dashboard | Shows identity, wallet, and approval status |

## Agent-Wallet responsibilities

Agent-Wallet owns:

- wallet setup
- credential presentation UX
- credential storage UX
- approval presentation flows
- wallet-based action approval
- connection to walt.id wallet APIs
- user-facing DID/VC management

Agent-Wallet does not own:

- runtime execution
- Kubernetes operations
- provider adapters
- AgentGraph execution
- policy engine

## Runtime approval flow

```txt
Runtime requests approval
  ↓
Agent-Identity defines required credential/claim
  ↓
Agent-Wallet presents approval request to user
  ↓
User signs/presents credential through wallet
  ↓
Agent-Identity verifies credential
  ↓
Runtime receives verified approval decision
```

## Example use case

```txt
User wants to reinstall a Kimsufi server
  ↓
Runtime marks action as high risk
  ↓
Agent-Identity requires approval credential
  ↓
Agent-Wallet asks user to approve/sign
  ↓
Approval is verified
  ↓
Runtime proceeds and writes audit trail
```
