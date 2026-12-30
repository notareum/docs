# Governance

Notareum governance is designed to move from foundation stewardship to community ownership over three years. The native mechanism is vote-escrowed NOTA (veNOTA): locking NOTA for longer periods grants proportionally greater voting power, which ties governance to long-term commitment. This page covers the NOTA token properties, the veNOTA lock mechanism, governable parameters, access control roles, and the decentralization roadmap, as of protocol v1.1.

The token, veNOTA, allocation, and roles 0 through 6 are carried over from v1.0 unchanged. v1.1 adds the parameters and restricted functions that come with minting, the Conformance Gate, and content reports.

## NOTA token

`NotareumNOTAToken` is an ERC-20 token with votes, permit, and burnable extensions.

| Property | Value |
|---|---|
| Name | Notareum |
| Symbol | NOTA |
| Decimals | 18 |
| Initial supply | 1,000,000,000 NOTA |
| Extensions | ERC20Votes, ERC20Permit, ERC20Burnable, ERC20Pausable |

The initial supply is minted once, at deployment, to an address the deployer names. Additional token minting is possible through `mint(address, uint256)`, restricted to `ROLE_OPERATOR`, for goal-oriented distribution tied to KPIs. (This is the token's own `mint`, unrelated to minting a `.nota` file on the registry.) See [$NOTA Token](../token/nota-token.md) for the economic design.

## veNOTA vote-escrow

`NotareumVeNOTA` is an ERC-721 contract where each locked position is an NFT.

```mermaid
flowchart LR
    A[Lock NOTA] --> B{Duration}
    B -->|91 days minimum| C[Low voting power]
    B -->|~1.5 years| D[Medium voting power]
    B -->|4 years maximum| E[10x voting power]
    C --> F[veNOTA NFT]
    D --> F
    E --> F
    F --> G[Time-decays to 0 at expiry]
```

### Lock parameters

| Parameter | Value |
|---|---|
| Minimum lock duration | 91 days |
| Maximum lock duration | 1,461 days (4 years) |
| Maximum voting multiplier | 10x |

### Creating a lock

```solidity
function createLock(uint256 amount, uint256 duration) external returns (uint256 tokenId);
```

* `amount`: NOTA to lock, greater than 0.
* `duration`: lock duration in seconds, from 91 days to 1,461 days.
* Returns an ERC-721 token ID representing the lock position.

### Voting power formula

Voting power decays linearly as the lock approaches expiry:

```
votingPower(tokenId) = amount * timeRemaining * MAX_MULTIPLIER / MAX_DURATION
```

`timeRemaining` is `lockEnd - block.timestamp`, or 0 once expired. At the maximum lock (1,461 days) voting power is `amount * 10`. At the minimum lock (91 days) it is `amount * 91 * 10 / 1461`, about `amount * 0.62`. At expiry it is 0.

### Managing lock positions

* `increaseLockAmount(tokenId, amount)`: add more NOTA to an existing lock.
* `extendLock(tokenId, newDuration)`: extend the lock end time. The new end must be later than the current one.
* `withdraw(tokenId)`: withdraw NOTA after the lock expires. Burns the NFT.

Only the NFT owner may modify or withdraw a position. See the [TypeScript SDK governance page](../sdks/typescript/governance.md) for code.

## Governance parameters

Parameters are organized into three categories by sensitivity.

### Category A: Critical

Require a veNOTA supermajority plus a timelock.

* Quorum sizes and approval thresholds for social verification
* Minimum stake requirements per tier
* Unbonding period duration
* Maximum burn rate
* Replacement of the Conformance Gate (`setConformanceGate`), which changes the ruleset every future mint must pass
* Upgrades of the protocol contracts (`upgradeToAndCall`), which can change any rule of a contract, including its constants

### Category B: Economic

Require a veNOTA majority.

* Active burn rate and treasury rate
* Alias registration fee (`aliasFee`)
* Verification fees per level
* Mint fee (`mintFee`, capped by the constant `MAX_MINT_FEE` of 10 NOTA)
* Maximum metadata size accepted by the gate (`maxMetadataBytes`, never above the format limit of 32,768 bytes)
* Social verification request timeout (`requestTimeout`, between 1 and 30 days)

### Category C: Operational

Require `ROLE_PROTOCOL_ADMIN`.

* Treasury address, burn address, fee collector address
* Removal of denylist entries

Pausing and unpausing contracts is restricted to `ROLE_PAUSER`.

Denylist additions are made by `ROLE_SLASHING_ARBITRATOR` as the outcome of an upheld [content report](dispute-resolution.md#content-reports), or by `ROLE_PROTOCOL_ADMIN`. Every addition and removal emits an event.

## Replacing the Conformance Gate

Replacing the [gate](minting-and-conformance-gate.md) changes what content can exist as a `.nota` file, so `setConformanceGate` takes effect only after a delay of at least 7 days (`GATE_REPLACEMENT_DELAY`).

With OpenZeppelin `AccessManager`, a delay belongs to a role grant, not to a function. Putting the delay on `ROLE_PROTOCOL_ADMIN` would hold every fee and parameter change for a week. The function therefore has a role of its own:

* `setConformanceGate` is the only function assigned to `ROLE_GATE_ADMIN`.
* Every grant of `ROLE_GATE_ADMIN` carries an execution delay of at least 7 days. A replacement is scheduled, is public for the whole delay, and is executed afterwards.
* The role's grant delay is also at least 7 days, so a newly added member cannot act sooner than an existing one.
* The new gate's source is published and verified before the replacement is scheduled.
* A new ruleset applies only to mints after it takes effect, and never relaxes the Content Safety Rules or the signature requirement.

`ROLE_ADMIN` can reassign any function to another role, so this guarantee is only as strong as the delay on `ROLE_ADMIN`. Before mainnet, `ROLE_ADMIN` must be held behind an execution delay of at least the same length. Pausing is unaffected: `ROLE_PAUSER` acts immediately, and a paused registry mints nothing while a corrected gate waits out its delay.

> **Specified, not yet implemented.** `ROLE_GATE_ADMIN` does not exist in the reference `NotareumAccessManager`. There, `setConformanceGate` is assigned to `ROLE_PROTOCOL_ADMIN` and carries no dedicated delay.

## Upgrading contracts

Seven of the nine contracts are [upgradeable](../smart-contracts/overview.md#upgrades). An upgrade of the registry could install a different gate or drop the rules the registry enforces itself, so the guarantee above holds only if upgrades wait at least as long. `upgradeToAndCall` takes effect only after a delay of at least 7 days (`UPGRADE_DELAY`), never shorter than the delay on gate replacement.

* `upgradeToAndCall` is the only function assigned to `ROLE_UPGRADER`.
* Every grant of `ROLE_UPGRADER` carries an execution delay of at least 7 days, and the role's grant delay is at least as long.
* The new implementation's source is published and verified before the upgrade is scheduled.
* An upgrade of the registry preserves every file record and does not change the EIP-712 domain, so every existing `notaId` stays valid.

As with the gate, the guarantee is only as strong as the delay on `ROLE_ADMIN`, which can grant the role.

> **Set by the deployer, not by the code.** The reference `NotareumAccessManager` defines `ROLE_UPGRADER` and assigns `upgradeToAndCall` to it. The delay belongs to each grant, and the contract does not enforce a minimum.

## Access control roles

All privileged operations are gated through `NotareumAccessManager`, which extends OpenZeppelin `AccessManager`.

| Role ID | Name | Description |
|---|---|---|
| 0 | `ROLE_ADMIN` | Root admin; manages all roles |
| 1 | `ROLE_PROTOCOL_ADMIN` | Protocol configuration: fees, limits, resource types, denylist removals |
| 2 | `ROLE_FEE_MANAGER` | Fee collection and distribution |
| 3 | `ROLE_SLASHING_ARBITRATOR` | Resolves and dismisses disputes and content reports; adds denylist entries |
| 4 | `ROLE_TREASURY` | Treasury management |
| 5 | `ROLE_PAUSER` | Emergency pause across all contracts |
| 6 | `ROLE_OPERATOR` | Contract-to-contract calls: the Verification Engine and Slashing Manager changing a file's status, staking record keeping |
| 7 | `ROLE_GATE_ADMIN` | Replaces the Conformance Gate, and nothing else. Specified; not yet in the reference contracts |
| 8 | `ROLE_UPGRADER` | Upgrades the protocol contracts, and nothing else. Granted only with an execution delay of at least 7 days |

## Progressive decentralization

Governance follows a three-phase roadmap.

**Year 1: Foundation Leadership.** A foundation multisig holds `ROLE_ADMIN` and `ROLE_PROTOCOL_ADMIN`. veNOTA voting is used for signaling and non-binding community feedback.

**Year 2: Hybrid Governance.** `ROLE_PROTOCOL_ADMIN` operations require a passing veNOTA vote followed by foundation multisig execution. Category B parameters are governed on-chain.

**Year 3+: Full Decentralization.** Community-elected councils hold administrative roles. A Governor contract holds `ROLE_PROTOCOL_ADMIN`. The foundation retains only an emergency multisig veto.

## Timelock

All governance-controlled Category A and B parameter changes should be subject to a timelock of at least 48 hours before execution, so that the community can review a proposal and respond before it takes effect. Gate replacement and contract upgrades have their own, longer delay as described above.

## Security considerations

**Plutocracy risk.** The 10x multiplier for long-term lockers gives large lockers disproportionate power. The protocol should implement voter participation thresholds and quorum minimums.

**Governance attack window.** The 14-day unbonding period limits how quickly an attacker can acquire and then exit validator stake after a governance attack. Lock periods from 91 days to 1,461 days further commit voting capital.

**Control of upgrades.** Whoever holds `ROLE_UPGRADER` can change any rule of an upgradeable contract. See [T12 in the threat model](security.md#threat-model).

**Control of the mint boundary.** Whoever controls gate replacement and the denylist controls which content can be minted. See [T10 in the threat model](security.md#threat-model).

## Related pages

* [$NOTA Token](../token/nota-token.md) for the token overview
* [veNOTA](../token/venota.md) for lock mechanics and examples
* [Fee Model](fee-model.md) for governable fee parameters
* [Minting and the Conformance Gate](minting-and-conformance-gate.md) for rulesets
* [Security](security.md) for the governance threat model
* [AccessManager contract](../smart-contracts/access-manager.md)
* [Participating in Governance guide](../guides/participating-in-governance.md)
