# Dispute Resolution

The protocol has two bonded challenge processes. A **validator dispute** accuses a validator of misconduct and can end in slashing. A **content report**, new in protocol v1.1, challenges a minted file and can end in its revocation. Both are decided by an arbitration committee. This page documents bonds, lifecycles, and outcomes for each.

| | Validator dispute | Content report |
|---|---|---|
| Challenges | A validator's attestation | A minted file |
| Opened with | `reportValidator` | `reportNota` |
| Bond | 1,000 / 5,000 / 25,000 NOTA by validator tier | 1,000 NOTA |
| If the challenge succeeds | Validator slashed; reporter gets the bond back plus 10% of the slash | File revoked; reporter gets the bond back |
| If it fails | Bond burned | Bond burned |
| Effect on the file | None | `DISPUTED` while open |

> **Specified, not yet implemented.** Content reports (`reportNota`, `respondToReport`, `resolveReport`, `dismissReport`) are in the v1.1 specification. The reference `NotareumSlashingManager` implements validator disputes only, and the TypeScript SDK has no client for either process. The registry already accepts the status transitions a content report makes. The section on [content reports](#content-reports) describes the specified behaviour.

## Validator disputes

Any party with evidence that a validator approved a file they should not have approved can report it.

```mermaid
flowchart TD
    A[reportValidator] --> B[Post NOTA bond]
    B --> C[evidenceHash stored<br/>raw evidence off-chain]
    C --> D[Arbitration committee]
    D --> E{Verdict}
    E -->|Guilty| F[Validator slashed]
    F --> G[Reporter gets bond back<br/>+ 10% of slash]
    F --> H[Other 90% of slash burned]
    E -->|Innocent| I[Bond burned]
    I --> J[Validator stake unaffected]
    E -->|Dismissed| K[Bond returned to reporter]
    K --> L[No slashing]
```

### Reporting

```solidity
function reportValidator(
    address validator,
    bytes32 notaId,
    bytes calldata evidence
) external returns (uint256 disputeId);
```

`notaId` names the file whose social verification is the subject of the dispute. In v1.0 this argument was a `resourceId`. The reference contract still spells the parameter and the struct field `resourceId`; the type is the same `bytes32`.

Rules:

* `validator` must be an active validator, with at least 10,000 NOTA staked.
* `evidence` must not be empty. It is hashed on-chain (`keccak256(evidence)`); the raw bytes are not stored.
* The reporter posts a NOTA bond set by the accused validator's current tier.

| Dispute level | Bond | Applies to a validator of tier |
|---|---|---|
| BASIC | 1,000 NOTA | `BASIC` |
| ENHANCED | 5,000 NOTA | `PROFESSIONAL` |
| INSTITUTIONAL | 25,000 NOTA | `ENTERPRISE` or `INSTITUTIONAL` |

### Resolution

```solidity
function resolveDispute(uint256 disputeId, bool guilty) external restricted;
function dismissDispute(uint256 disputeId) external restricted;
```

Both are restricted to `ROLE_SLASHING_ARBITRATOR`. The arbitration committee reviews the evidence off-chain and renders a verdict.

**Guilty.**

1. The validator's current tier determines the [slash rate](slashing.md#slash-rates-by-tier).
2. `slashedAmount = (stakedAmount * slashBps) / 10000`.
3. The tokens move from `NotareumValidatorStaking` to `NotareumSlashingManager`.
4. `reporterReward = (slashedAmount * 1000) / 10000` (10%). The rest, `slashedAmount - reporterReward`, is forwarded to `burnAddress`.
5. The reporter receives `bondAmount + reporterReward`.

**Innocent.** The reporter's bond is transferred to `burnAddress`. The validator's stake is unaffected.

**Dismissed.** The bond is returned without penalty and no one is slashed. Used when a dispute was filed in error.

```
OPEN --> RESOLVED_GUILTY
OPEN --> RESOLVED_INNOCENT
OPEN --> DISMISSED
```

A dispute only moves from `OPEN`. Once resolved or dismissed it is final.

### Dispute struct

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
```

### Example: reporter math

A `BASIC` tier validator with 10,000 NOTA staked is caught approving a false file. The reporter posts a 1,000 NOTA bond and the committee rules guilty.

* Slash: 25% of 10,000 = 2,500 NOTA
* Reporter reward: 10% of 2,500 = 250 NOTA
* Burned: 2,500 - 250 = 2,250 NOTA
* Reporter receives: 1,000 (bond) + 250 (reward) = 1,250 NOTA

An `ENTERPRISE` validator with 250,000 NOTA is caught in coordinated collusion.

* Slash: 50% of 250,000 = 125,000 NOTA
* Reporter posted: 25,000 NOTA bond
* Reporter reward: 10% of 125,000 = 12,500 NOTA
* Burned: 125,000 - 12,500 = 112,500 NOTA
* Reporter receives: 25,000 + 12,500 = 37,500 NOTA

## Content reports

Every file is registered at creation, and the [Conformance Gate](minting-and-conformance-gate.md) can only refuse what a contract can detect. Content that conforms but is false or harmful needs a way out of the registry. A content report is that way. It challenges a file, not a validator.

```solidity
function reportNota(bytes32 notaId, ReportReason reason, bytes calldata evidence)
    external returns (uint256 reportId);
function respondToReport(uint256 reportId, bytes calldata evidence) external;
function resolveReport(uint256 reportId, bool upheld, bool denyResource, bool denyIssuer)
    external restricted;
function dismissReport(uint256 reportId) external restricted;
```

| Reason | Value | Meaning |
|---|---|---|
| `NON_CONFORMING` | 0 | The file violates a format or content rule that the gate did not catch. |
| `FALSE_CONTROL` | 1 | The issuer does not control the resource the file claims. |
| `IMPERSONATION` | 2 | The file's name or issuer name passes it off as another entity. |
| `MALICIOUS_RESOURCE` | 3 | The resource is a phishing address, a drainer contract, or a counterfeit asset. |

Rules:

* The file's status must be `REGISTERED` or `VERIFIED`. Only one report may be open per file.
* `evidence` must not be empty. It is hashed on-chain, as for validator disputes.
* The reporter posts `CONTENT_REPORT_BOND`: 1,000 NOTA, equal to the BASIC dispute bond.
* The file's status becomes `DISPUTED`, and its prior status is recorded. Readers show a warning on a disputed file.
* The issuer may answer with `respondToReport`. The response is hashed on-chain.

`resolveReport` and `dismissReport` are restricted to `ROLE_SLASHING_ARBITRATOR`.

```mermaid
flowchart TD
    A[reportNota] --> B[Post 1,000 NOTA bond]
    B --> C[File becomes DISPUTED]
    C --> D[Issuer may respond]
    D --> E{Arbitration}
    E -->|Upheld| F[File REVOKED]
    F --> G[Optional: deny resource or issuer]
    F --> H[Bond returned]
    E -->|Rejected| I[File returns to prior status]
    I --> J[Bond burned]
    E -->|Dismissed| K[File returns to prior status]
    K --> L[Bond returned]
```

**Upheld.**

1. The file's status becomes `REVOKED`. If it was canonical, the [canonical pointer](resource-registry.md#the-canonical-slot) is cleared.
2. If `denyResource` or `denyIssuer` is set, the resource or the issuer account is added to the [denylist](minting-and-conformance-gate.md#denylist) and can no longer be minted.
3. The reporter's bond is returned.

An upheld report against a file that was `VERIFIED` does not slash anyone by itself. It is evidence. The reporter, or anyone else, may then call `reportValidator` against each validator who approved the file, and those disputes proceed as described above, with the usual reporter reward.

**Rejected.** The file returns to the status it was disputed from, and the reporter's bond is burned. If the issuer's successor was verified while the report was open, the file becomes `SUPERSEDED` instead.

**Dismissed.** The file returns to the status it was disputed from, with the same exception, and the bond is returned.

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

## Evidence handling

Evidence is hashed on-chain and stored off-chain. The on-chain hash makes submitted evidence tamper-evident but does not make it available. Reporters should store evidence in a decentralized system such as IPFS and submit the CID as the evidence payload, so that any party can retrieve and check it.

## Why failed challenges burn the bond

If bonds were returned on innocent verdicts and rejected reports, frivolous challenges would be free and the arbitration committee would be buried in them. Burning the bond puts a real cost on bad-faith challenges while leaving a reward for good-faith whistleblowers.

## Arbitration committee

Arbitration is centralized to `ROLE_SLASHING_ARBITRATOR`. The role should be held by a multisig with a minimum 3-of-5 threshold. The committee is a bootstrapping compromise on the path to on-chain arbitration through governance voting.

## Security considerations

**Reports as a denial of service on files.** A report moves a file to `DISPUTED`, and readers warn on disputed files. An attacker can therefore degrade a legitimate file for the price of a bond they will lose: 1,000 NOTA per file per round. Arbitrators should resolve reports against `VERIFIED` files first. A fixed resolution deadline is future work.

**Arbitrator power.** The arbitrator can revoke a file and add a resource or an issuer to the denylist. Every denylist change is a public event, and removals require `ROLE_PROTOCOL_ADMIN`.

## Related pages

* [Slashing](slashing.md) for slash mechanics
* [Resource Registry](resource-registry.md) for the `DISPUTED` status and the canonical slot
* [Staking and Tiers](staking-and-tiers.md) for tier thresholds
* [Governance](governance.md) for progressive decentralization of arbitration
* [SlashingManager contract](../smart-contracts/slashing-manager.md)
