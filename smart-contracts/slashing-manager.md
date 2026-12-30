# SlashingManager

`NotareumSlashingManager` is where misconduct is reported and penalized. Anyone with evidence that a validator approved a file they should not have can open a dispute by posting a NOTA bond. An arbitrator resolves it. A guilty verdict slashes the validator's stake and rewards the reporter. An innocent verdict burns the reporter's bond.

Protocol v1.1 also gives this contract a second job, content reports, which challenge a minted file instead of a validator. Content reports are specified but are not in the contract yet.

The protocol-level explanation is in [Slashing](../protocol/slashing.md) and [Dispute Resolution](../protocol/dispute-resolution.md).

## Validator disputes

```mermaid
flowchart TD
    A[reportValidator] --> B[Reporter posts a NOTA bond]
    B --> C[Evidence hash stored on-chain]
    C --> D{Arbitrator verdict}
    D -->|Guilty| E[Validator stake slashed]
    E --> F[90% of the slash sent to the burn address]
    E --> G[Reporter receives bond plus 10% of the slash]
    D -->|Innocent| H[Bond sent to the burn address]
    D -->|Dismissed| I[Bond returned, no slash]
```

A dispute only moves out of `OPEN`. Once resolved or dismissed it is final.

```solidity
enum DisputeStatus { OPEN, RESOLVED_GUILTY, RESOLVED_INNOCENT, DISMISSED }
enum DisputeLevel { BASIC, ENHANCED, INSTITUTIONAL }
```

### `reportValidator`

```solidity
function reportValidator(
    address validator,
    bytes32 notaId,
    bytes calldata evidence
) external whenNotPaused returns (uint256 disputeId);
```

`notaId` names the file whose social verification is the subject of the dispute.

- `validator` must be an active validator, with at least 10,000 NOTA staked. Otherwise the call reverts with `NotAValidator`.
- `evidence` must not be empty, or the call reverts with `InvalidEvidence`. Only `keccak256(evidence)` is stored. The raw bytes are not.
- The reporter's bond is transferred from the caller, who must have approved the slashing manager.
- Dispute IDs start at 1. Emits `DisputeReported`.

The bond depends on the accused validator's tier at the time of the report:

| Validator tier | Dispute level | Bond |
|---|---|---|
| `BASIC` | `BASIC` | 1,000 NOTA |
| `PROFESSIONAL` | `ENHANCED` | 5,000 NOTA |
| `ENTERPRISE`, `INSTITUTIONAL` | `INSTITUTIONAL` | 25,000 NOTA |

Because only a hash is kept, evidence has to be retrievable from somewhere else. Publish it to content-addressed storage such as IPFS and submit the CID as the evidence bytes.

> **Specified, not yet implemented.** In the current source the argument, the `Dispute` member, and the `DisputeReported` event field are still named `resourceId`. The type is `bytes32` either way, so the call encoding is the same, but decoded structs and events use the old name. The contract stores the value as given and does not check it against the registry or the verification engine.

### `resolveDispute`

```solidity
function resolveDispute(uint256 disputeId, bool guilty) external restricted whenNotPaused;
```

Restricted to `ROLE_SLASHING_ARBITRATOR`.

**Guilty**

1. The slash rate is read for the validator's current tier.
2. `slashedAmount = (stakedAmount * slashBps) / 10000`.
3. `NotareumValidatorStaking.slash` reduces the stake and transfers the slashed tokens to the slashing manager.
4. `reporterReward = (slashedAmount * REPORTER_REWARD_BPS) / 10000`, which is 10%.
5. The rest, `slashedAmount - reporterReward`, is forwarded to `burnAddress`.
6. The reporter receives `bondAmount + reporterReward`.

| Tier | Slash rate |
|---|---|
| `BASIC` | 25% (2500 bps) |
| `PROFESSIONAL` | 35% (3500 bps) |
| `ENTERPRISE` | 50% (5000 bps) |
| `INSTITUTIONAL` | 75% (7500 bps) |

The reward comes out of the slashed tokens. The other NOTA the contract holds is the bonds of open disputes, and a verdict moves no bond but its own.

> **Fixed in the source, not yet on the testnets.** The deployed slashing managers burn the whole slash and pay the reward from the NOTA they hold, which can be the bonds of other disputes, up to their balance. No dispute had been filed on any testnet when this was found. The fix is an upgrade, and upgrades wait for the governance layer that will hold `ROLE_UPGRADER`.

Slashing reaches only the validator's current stake. Tokens already in an unbonding request are not slashable.

**Innocent**

The reporter's bond is transferred to `burnAddress`. The validator's stake is untouched. Burning the bond is what makes a frivolous report cost something.

Either verdict emits `DisputeResolved(disputeId, guilty, slashedAmount, reporterReward)`.

### `dismissDispute`

```solidity
function dismissDispute(uint256 disputeId) external restricted;
```

Restricted to `ROLE_SLASHING_ARBITRATOR`. Closes the dispute, returns the bond to the reporter, and slashes no one. It is for disputes filed in error. Emits `DisputeDismissed`.

### Reading a dispute

```solidity
struct Dispute {
    address reporter;
    address validator;
    bytes32 notaId;
    bytes32 evidenceHash;
    uint256 bondAmount;
    DisputeLevel level;
    DisputeStatus status;
    uint256 createdAt;
    uint256 resolvedAt;
}

function getDispute(uint256 disputeId) external view returns (Dispute memory);
```

`getDispute` returns a zeroed struct for an unknown ID.

## Content reports

A content report challenges a file, not a validator. The Conformance Gate can only refuse what a contract can detect, so content that conforms but is false or harmful needs a way out of the registry. This is it.

```
reportNota(bytes32 notaId, ReportReason reason, bytes calldata evidence) -> uint256 reportId
respondToReport(uint256 reportId, bytes calldata evidence)
resolveReport(uint256 reportId, bool upheld, bool denyResource, bool denyIssuer)
dismissReport(uint256 reportId)
```

| Reason | Value | Meaning |
|---|---|---|
| `NON_CONFORMING` | 0 | The file violates a format or content rule that the gate did not catch. |
| `FALSE_CONTROL` | 1 | The issuer does not control the resource the file claims. |
| `IMPERSONATION` | 2 | The file's name or issuer name passes it off as another entity. |
| `MALICIOUS_RESOURCE` | 3 | The resource is a phishing address, a drainer contract, or a counterfeit asset. |

Rules:

- The file's status must be `REGISTERED` or `VERIFIED`. Only one report may be open per file.
- `evidence` must not be empty. It is hashed on-chain, as for validator disputes.
- The reporter posts `CONTENT_REPORT_BOND`, 1,000 NOTA.
- The file's status becomes `DISPUTED`, and the registry records the status it was disputed from.
- The issuer may answer with `respondToReport`. The response is hashed on-chain.

`resolveReport` and `dismissReport` are restricted to `ROLE_SLASHING_ARBITRATOR`.

| Outcome | File | Bond |
|---|---|---|
| Upheld | Becomes `REVOKED`. If it was canonical, the canonical pointer is cleared. With `denyResource` or `denyIssuer`, the resource or the issuer account is added to the registry denylist. | Returned |
| Rejected | Returns to the status it was disputed from. | Burned |
| Dismissed | Returns to the status it was disputed from. | Returned |

If the issuer's successor was verified while the report was open, a rejected or dismissed report leaves the file `SUPERSEDED` instead.

An upheld report against a file that was `VERIFIED` does not slash anyone by itself. It is evidence. Anyone may then call `reportValidator` against each validator who approved the file, and those disputes proceed as above.

```solidity
struct ContentReport {
    address reporter;
    bytes32 notaId;
    ReportReason reason;
    bytes32 evidenceHash;
    bytes32 responseHash;
    uint256 bondAmount;
    NotaStatus priorStatus;
    ReportStatus status; // OPEN, UPHELD, REJECTED, DISMISSED
    uint256 createdAt;
    uint256 resolvedAt;
}
```

> **Specified, not yet implemented.** None of the content report functions, `ReportReason`, `ContentReport`, or `CONTENT_REPORT_BOND` exist in the contract. The registry already supports the `DISPUTED` transitions and the arbitrator's denylist functions, but the slashing manager holds no reference to the registry and nothing calls them. Until this lands, only the issuer can end a file, by revoking or superseding it.

## Constants and state

| Name | Value or meaning |
|---|---|
| `BOND_BASIC` | 1,000 NOTA |
| `BOND_ENHANCED` | 5,000 NOTA |
| `BOND_INSTITUTIONAL` | 25,000 NOTA |
| `REPORTER_REWARD_BPS` | 1000, which is 10% of the slashed amount, paid out of it |
| `nota` | The NOTA token. Set at initialization; no function changes it. |
| `staking` | The `NotareumValidatorStaking` contract. Set at initialization; no function changes it. |
| `burnAddress` | Where slashed tokens and forfeited bonds are sent. Set by `setBurnAddress`. |

## Access control

| Function | Role |
|---|---|
| `resolveDispute`, `dismissDispute` | `ROLE_SLASHING_ARBITRATOR` |
| `resolveReport`, `dismissReport` | `ROLE_SLASHING_ARBITRATOR` |
| `setBurnAddress` | `ROLE_PROTOCOL_ADMIN` |
| `pause`, `unpause` | `ROLE_PAUSER` |
| `upgradeToAndCall` | `ROLE_UPGRADER`, with an execution delay of at least 7 days |
| `reportValidator`, `reportNota`, `respondToReport` | Any account |

The slashing manager itself must hold `ROLE_SLASHING_ARBITRATOR`, because `NotareumValidatorStaking.slash` is restricted to that role. Without it a guilty verdict reverts. The deployment script does not grant it. See [AccessManager](access-manager.md).

`reportValidator` and `resolveDispute` are blocked while the contract is paused. `dismissDispute` is not.

Arbitration is centralized in `ROLE_SLASHING_ARBITRATOR`. The specification treats this as a bootstrapping compromise and says the role should be held by a multisig with at least a 3-of-5 threshold.

## Events

```solidity
event DisputeReported(
    uint256 indexed disputeId,
    address indexed reporter,
    address indexed validator,
    bytes32 notaId,
    DisputeLevel level,
    uint256 bond
);
event DisputeResolved(
    uint256 indexed disputeId,
    bool guilty,
    uint256 slashedAmount,
    uint256 reporterReward
);
event DisputeDismissed(uint256 indexed disputeId);
event BurnAddressUpdated(address newBurnAddress);
event ContractPaused(address indexed by);
event ContractUnpaused(address indexed by);
```

## Errors

| Error | Raised when |
|---|---|
| `NotAValidator(address validator)` | The reported address is not an active validator. |
| `InvalidEvidence()` | `evidence` is empty. |
| `DisputeNotFound(uint256 disputeId)` | No dispute has this ID. |
| `DisputeAlreadyResolved(uint256 disputeId)` | The dispute is no longer `OPEN`. |
| `ZeroAddress()` | A zero address was passed to `initialize` or to `setBurnAddress`. |

## SDK usage

The TypeScript SDK has no slashing client. It exports `NotareumSlashingManagerABI`, and the contract can be called with any ethers `Contract`.

```typescript
import { Contract, toUtf8Bytes } from "ethers";

const slashing = new Contract(
  contracts.slashingManager,
  [
    "function reportValidator(address validator, bytes32 notaId, bytes evidence) returns (uint256)",
    "function BOND_BASIC() view returns (uint256)",
  ],
  signer,
);
const token = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 value) returns (bool)"],
  signer,
);

// The bond for a BASIC tier validator. The slashing manager pulls it.
const bond: bigint = await slashing.BOND_BASIC();
await (await token.approve(contracts.slashingManager, bond)).wait();

// Only the hash of the evidence is stored. Submit a reference others can fetch.
const evidence = toUtf8Bytes("ipfs://bafy...");
await (await slashing.reportValidator(validator, notaId, evidence)).wait();
```

## Related pages

- [ValidatorStaking](validator-staking.md)
- [VerificationEngine](verification-engine.md)
- [NotaRegistry](nota-registry.md)
- [AccessManager](access-manager.md)
- [Slashing](../protocol/slashing.md)
- [Dispute Resolution](../protocol/dispute-resolution.md)
