# TypeScript: Staking

`StakingClient`, reached as `ntm.staking`, wraps `NotareumValidatorStaking`. NOTA holders stake to become validators, who attest to files during social verification. Staking is unchanged between protocol v1.0 and v1.1 (draft); what changed in SDK 2.x is the method names, which now match the contract.

## Tiers

The contract assigns a tier from the amount staked. The SDK exposes it as `StakingTier`.

```typescript
enum StakingTier {
  NONE = 0,           // below the minimum: not an active validator
  BASIC = 1,
  PROFESSIONAL = 2,
  ENTERPRISE = 3,
  INSTITUTIONAL = 4,
}
```

| Tier | Minimum stake | Daily attestation limit | Slash rate | Reward multiplier |
|------|---------------|-------------------------|------------|-------------------|
| `BASIC` | 10,000 NOTA | 100 | 25% | 1.0x |
| `PROFESSIONAL` | 50,000 NOTA | 500 | 35% | 1.5x |
| `ENTERPRISE` | 250,000 NOTA | 2,500 | 50% | 2.5x |
| `INSTITUTIONAL` | 1,000,000 NOTA | Unlimited | 75% | 4.0x |

## Write methods

Every write returns the transaction hash and simulates the call first.

### Staking

```typescript
stake(amount: bigint): Promise<string>
```

Stakes NOTA to become a validator, or adds to an existing stake. The total must reach the 10,000 NOTA minimum. The staking contract pulls the tokens, so approve `amount` to it first. The tier is recomputed after the deposit.

### Unstaking

```typescript
requestUnstake(amount: bigint): Promise<string>
completeUnstake(): Promise<string>
```

`requestUnstake` starts unbonding `amount`. That amount leaves the stake at once, so the tier is recomputed immediately and can drop, and it can be withdrawn after the 14-day unbonding period. You can make several requests; each has its own release time.

`completeUnstake` withdraws every unbonding request whose release time has passed. It reverts when nothing is ready.

### Claiming rewards

```typescript
claimRewards(): Promise<string>
```

Claims the rewards accrued in the staking contract. Fee-manager rewards are separate and are claimed with `ntm.fee.claimReward()`.

## Read methods

```typescript
getValidatorInfo(address: string): Promise<ValidatorInfo>
isValidator(address: string): Promise<boolean>
getTier(address: string): Promise<StakingTier>
getUnbondingRequests(address: string): Promise<UnbondingRequest[]>
getDailyVerificationsRemaining(address: string): Promise<bigint | null>
getTierMinimum(tier: StakingTier): bigint | null
getSlashRate(tier: StakingTier): Promise<bigint>
```

`getValidatorInfo` returns the contract's record. An address that never staked returns zeros and tier `NONE`.

```typescript
interface ValidatorInfo {
  stakedAmount: bigint;          // NOTA in wei; excludes amounts that are unbonding
  tier: StakingTier;
  accuracyNumerator: bigint;
  accuracyDenominator: bigint;
  verificationCount: bigint;     // attestations over the validator's lifetime
  rewardsAccrued: bigint;        // not yet claimed, in wei
  dailyVerifications: bigint;    // attestations on lastResetDay
  lastResetDay: bigint;          // Unix time divided by 86,400
}
```

`getUnbondingRequests` returns every request an address has made, claimed ones included:

```typescript
interface UnbondingRequest {
  index: number;        // position in the contract's array
  amount: bigint;
  releaseTime: bigint;  // Unix seconds from which the amount can be withdrawn
  claimed: boolean;
}
```

The other reads:

- `isValidator` is `true` when the address has at least the minimum stake and may attest.
- `getTier` returns the tier of the current stake.
- `getDailyVerificationsRemaining` returns the attestations a validator may still submit today, or `null` for the unlimited `INSTITUTIONAL` tier. The count resets when a new UTC day begins.
- `getTierMinimum` returns a tier's minimum stake in wei, or `null` for `NONE`. It is a local lookup and does not call the chain.
- `getSlashRate` returns the share of a stake slashed on a guilty verdict, in basis points.

## Full example

```typescript
import { Contract, parseUnits } from "ethers";
import { Notareum, NotareumNOTATokenABI, StakingTier } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });
const me = await signer.getAddress();

// 1. Approve NOTA for the staking contract
const amount = parseUnits("10000", 18);   // the BASIC minimum
const nota = new Contract(contracts.notaToken, NotareumNOTATokenABI, signer);
await (await nota.approve(ntm.staking.address, amount)).wait();

// 2. Stake
await ntm.staking.stake(amount);

// 3. Inspect
const info = await ntm.staking.getValidatorInfo(me);
console.log(StakingTier[info.tier], info.stakedAmount);
console.log("left today:", await ntm.staking.getDailyVerificationsRemaining(me));

// 4. Exit, in two steps
await ntm.staking.requestUnstake(amount);
const [request] = await ntm.staking.getUnbondingRequests(me);
console.log("withdrawable from", new Date(Number(request.releaseTime) * 1000));
// 14 days later:
await ntm.staking.completeUnstake();
```

Wait for each transaction to be mined before sending the next one. The write methods return as soon as the transaction is sent; use `provider.waitForTransaction(hash)` when a later step depends on it.

## Related pages

- [Verification](verification.md)
- [Governance](governance.md)
- [API Reference](api-reference.md)
- [Staking and Tiers](../../protocol/staking-and-tiers.md)
- [Slashing](../../protocol/slashing.md)
- [Becoming a Validator](../../guides/becoming-a-validator.md)
