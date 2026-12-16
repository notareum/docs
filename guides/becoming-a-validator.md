# Becoming a Validator

Validators perform social verification. When someone submits a minted `.nota` file to the Verification Engine, validators check it and vote to approve or reject it. They earn NOTA from verification fees, and they put stake at risk: a validator who approves a file that fails the required checks can be disputed and slashed. This guide walks through tiers, staking, the attestation workflow, daily limits, rewards, and exit, under protocol v1.1 (draft).

Examples use the TypeScript SDK 2.x and reuse `provider`, `signer`, `contracts`, and `ntm` from the [Quick Start](../getting-started/quickstart.md).

## Requirements at a glance

| Tier | Min stake | Daily attestations | Reward multiplier | Slash rate |
|------|-----------|--------------------|-------------------|------------|
| BASIC | 10,000 NOTA | 100 | 1.0x | 25% |
| PROFESSIONAL | 50,000 NOTA | 500 | 1.5x | 35% |
| ENTERPRISE | 250,000 NOTA | 2,500 | 2.5x | 50% |
| INSTITUTIONAL | 1,000,000 NOTA | unlimited | 4.0x | 75% |

A higher tier can attest more per day and exposes a larger share of its stake to slashing. Any active validator, whatever its tier, can attest to a request at any verification level.

Full economics are on the [Staking and Tiers](../protocol/staking-and-tiers.md) page.

## Prerequisites

- An account holding enough NOTA for the tier you target. There is no mainnet deployment, so there is no market for it. On the [testnets](../reference/contract-addresses.md) and on a local deployment the deployer account holds the initial supply, and there is no faucet for test NOTA yet.
- Gas on the registry chain for a handful of transactions (approval, stake, attestations, later unstake).
- A service that watches for `VerificationRequested` events, runs your checks, and submits attestations. Attesting by hand does not scale past a few requests.

## Step 1: Approve the staking contract

```typescript
import { Contract, parseUnits } from "ethers";

const stakeAmount = parseUnits("50000", 18); // PROFESSIONAL tier
const nota = new Contract(
  contracts.notaToken,
  ["function approve(address spender, uint256 amount) returns (bool)"],
  signer,
);
await (await nota.approve(ntm.staking.address, stakeAmount)).wait();
```

## Step 2: Stake

```typescript
const txHash = await ntm.staking.stake(stakeAmount);
await provider.waitForTransaction(txHash);
console.log("Staked:", txHash);
```

The contract assigns your tier from your total stake. The total must reach the 10,000 NOTA minimum. If you stake more later, the amount is added and the tier is recalculated; you never need to re-stake.

## Step 3: Check your tier

```typescript
import { StakingTier } from "@notareum/sdk";
import { formatUnits } from "ethers";

const me = await signer.getAddress();
const info = await ntm.staking.getValidatorInfo(me);

console.log("Tier:", StakingTier[info.tier]);
console.log("Staked:", formatUnits(info.stakedAmount, 18), "NOTA");
console.log("Active validator:", await ntm.staking.isValidator(me));
```

You are an active validator as soon as your stake is at least 10,000 NOTA.

## Step 4: Know what you are attesting to

Every file you will see has already passed the Conformance Gate, so it is well formed, inert, and signed by its issuer. Your job is the part a contract cannot do. Approve a file only if every one of these holds:

| Check | Requirement |
|---|---|
| Conformance | The file, rebuilt from its mint event, parses under the strict reader rules. Its metadata is valid JSON and fits its type. Strings are in Unicode NFC. |
| Identifier | The identifier is valid for its chain, including chain-native checksums and encodings the gate cannot evaluate (Bitcoin, Solana, and other non-EVM formats). |
| Existence | The resource exists on the named chain: the contract is deployed, the transaction is mined, the token is minted, the CID resolves. |
| Control | If the control proof is `CLAIMED`, evidence establishes the issuer's association with the resource: a valid native control proof in the metadata, a contract's deployer or owner, a transaction's sender, a token's current owner. |
| Identity | The name and issuer name do not impersonate another entity. Treat mixed-script and look-alike names as suspect. |
| Safety | The resource is not known to be a phishing address, a drainer contract, or a counterfeit of another asset. |

The checks are the same at every verification level. A higher level only means more validators must vote.

## Step 5: Run an attestation service

Subscribe to the engine's `VerificationRequested` event, rebuild the file from the chain, run your checks, and vote.

```typescript
import { Contract } from "ethers";
import {
  NotaConformanceError,
  NotaContainerError,
  NotareumVerificationEngineABI,
} from "@notareum/sdk";

const engine = new Contract(ntm.verification.address, NotareumVerificationEngineABI, provider);

engine.on("VerificationRequested", async (requestId, notaId, level) => {
  let approved: boolean;
  try {
    // Rebuild the file from its NotaMinted event and read it strictly.
    const bytes = await ntm.registry.reconstruct(notaId);
    const { file, standing } = await ntm.nota.verify(bytes);

    // Your own implementation of the six checks above.
    approved = await evaluate(file, standing, level);
  } catch (err) {
    // No valid file exists for this record: reject. Anything else is an
    // infrastructure failure, and voting on it would be a guess.
    if (!(err instanceof NotaConformanceError || err instanceof NotaContainerError)) throw err;
    approved = false;
  }

  await ntm.verification.submitAttestation(notaId, approved);
});
```

`reconstruct` checks the rebuilt file with the strict reader and throws if no valid file can be built from the mint event. That happens when someone bypassed the SDK and minted metadata that is not canonical JSON. The specification requires validators to reject such a file.

Each validator votes once per request, and a second vote reverts. The request resolves as soon as the votes reach the quorum for its level.

> **Specified, not yet implemented.** The specification gives every request a deadline (`requestTimeout`, 7 days initially) after which attestations are refused and the request can be expired. The reference contracts do not implement the deadline yet.

## What gets you slashed

Voting differently from other validators is not an offence. Slashing happens through a dispute:

1. Anyone can report a validator with `reportValidator`, naming the file whose verification is in question, supplying evidence, and posting a bond.
2. An arbitrator reviews the evidence.
3. On a guilty verdict, your tier's slash rate is applied to your stake, the slashed NOTA is burned, and the reporter gets the bond back plus a reward of 10% of the slashed amount. On an innocent verdict the reporter's bond is burned.

What exposes you is approving a file that fails any check in Step 4. Approving a `CLAIMED` file without evidence of control is the clearest example. See [Slashing](../protocol/slashing.md) and [Dispute Resolution](../protocol/dispute-resolution.md).

## Daily verification limits

Each tier has a daily attestation budget. The contract counts attestations per UTC day and refuses one that would exceed the limit.

```typescript
const remaining = await ntm.staking.getDailyVerificationsRemaining(me);
console.log(remaining === null ? "No daily limit" : `Attestations left today: ${remaining}`);
```

The INSTITUTIONAL tier has no limit, and the call returns `null` for it.

## Rewards

- **Approved requests.** The full verification fee is divided equally among the validators who approved, and paid to them when the request resolves.
- **Rejected requests.** Half of the fee is refunded to the requester. The other half goes to the fee manager.
- **Fee manager distributions.** The fee manager splits what it collects between a burn, the treasury, and validators (10%, 20%, and 70% by default). Your share accumulates until you claim it.

```typescript
const pending = await ntm.fee.getPendingReward(me);
if (pending > 0n) await ntm.fee.claimReward();

// Rewards accrued on your staking record are claimed separately.
if (info.rewardsAccrued > 0n) await ntm.staking.claimRewards();
```

The tier reward multipliers in the table above are defined in the staking contract. The Verification Engine's fee split is equal per approving validator and does not apply them; the specification leaves stake-weighted distribution to a future version. See [Fee Model](../protocol/fee-model.md).

## Exiting

Unstaking goes through a 14-day unbonding period.

```typescript
// Start unbonding. The amount leaves your stake at once and your tier is recalculated.
await ntm.staking.requestUnstake(stakeAmount);

// 14 days later: withdraw every request whose release time has passed.
await ntm.staking.completeUnstake();

const requests = await ntm.staking.getUnbondingRequests(me);
```

If the amount you unbond takes your stake below 10,000 NOTA, you stop being an active validator immediately and can no longer attest. Tokens that are already unbonding are not reached by slashing; the specification notes this as a known limitation that a later version may change.

## Next

- [Slashing](../protocol/slashing.md)
- [Validator Network protocol page](../protocol/validator-network.md)
- [Verification Engine](../protocol/verification-engine.md)
- [Participating in Governance](participating-in-governance.md) to take part in protocol decisions
