# TypeScript: API Reference

The public surface of `@notareum/sdk` 2.x, which implements protocol v1.1 (draft). Read methods need only a `provider`. Write methods need a `signer` and throw `SignerRequiredError` without one.

Unless noted, a write method returns the transaction hash as a string and simulates the call before sending it. The mint methods return a `MintResult` instead.

Upgrading from 1.x? See [Migrating from 1.x](migrating-from-1x.md).

## Factory

```typescript
function Notareum(config: ClientConfig): NotareumInstance

interface ClientConfig {
  provider: Provider;                                   // ethers v6
  signer?: Signer;                                      // ethers v6
  contracts: ContractAddresses;
  confirmations?: number;                               // default 1
  pollingInterval?: number;                             // milliseconds, default 1000
  trustedRegistries?: readonly RegistryDeployment[];    // besides the configured registry
}

interface ContractAddresses {
  accessManager: string;
  notaToken: string;
  veNota: string;
  validatorStaking: string;
  notaRegistry: string;
  conformanceGate?: string;    // optional: read from the registry when omitted
  verificationEngine: string;
  slashingManager: string;
  feeManager: string;
}

interface NotareumInstance {
  readonly nota: NotaFileClient;
  readonly registry: RegistryClient;
  readonly verification: VerificationClient;
  readonly staking: StakingClient;
  readonly governance: GovernanceClient;
  readonly fee: FeeClient;
}

interface RegistryDeployment {
  chainId: number;
  address: string;
}
```

No contract addresses are published for protocol v1.1. See [Contract Addresses](../../reference/contract-addresses.md).

## `NotaFileClient` (`ntm.nota`)

```typescript
class NotaFileClient {
  constructor(registry?: RegistryClient, options?: NotaFileClientOptions);

  // Mint flow
  compose(input: CreateNotaOptions | NotaDraftInput): Promise<NotaDraft>;
  typedData(draft: NotaDraft | NotaContent): Promise<NotaTypedData>;
  signatureFromWallet(rawSignature: string, draft: NotaDraft | NotaContent): Promise<NotaSignature>;
  sign(draft: NotaDraft | NotaContent, signer?: Signer): Promise<NotaSignature>;
  mint(draft: NotaDraft, signature?: NotaSignature | string, options?: MintOptions): Promise<MintResult>;
  create(input: CreateNotaOptions | NotaDraftInput, options?: MintOptions): Promise<MintResult>;
  fromTransaction(
    transactionHash: string,
    options?: MintOptions & { notaId?: string }
  ): Promise<MintResult>;

  // Reading
  read(file: Uint8Array, options?: ReadNotaOptions): NotaFile;
  open(file: Uint8Array): Promise<NotaFile>;
  verify(file: Uint8Array): Promise<NotaVerification>;

  // Legacy v1.0 JSON documents
  isLegacy(file: Uint8Array | string): boolean;
  importLegacy(document: string | Uint8Array, options?: LegacyImportOptions): LegacyImport;

  readonly ResourceType: typeof ResourceType;
}

interface NotaFileClientOptions {
  signer?: Signer;
  trustedRegistries?: readonly RegistryDeployment[];
}

interface NotaVerification {
  file: NotaFile;
  standing: NotaStanding;
}
```

Explained in [.nota Files](nota-files.md).

## `RegistryClient` (`ntm.registry`)

```typescript
class RegistryClient {
  readonly address: string;
  constructor(address: string, provider: Provider, signer?: Signer, options?: RegistryClientOptions);

  // Deployment and gate
  deployment(): Promise<RegistryDeployment>;
  conformanceGate(): Promise<string>;
  ruleset(): Promise<number>;
  chainTime(): Promise<number>;
  isContractAccount(account: string): Promise<boolean>;

  // Minting
  check(draft: NotaDraft, signature?: NotaSignature | string): Promise<PreflightResult>;
  quoteMintFees(draft: NotaDraft): Promise<MintFees>;
  mint(draft: NotaDraft, signature: NotaSignature | string, options?: MintOptions): Promise<MintResult>;
  mintedFromTransaction(
    transactionHash: string,
    options?: MintOptions & { notaId?: string }
  ): Promise<MintResult>;
  reconstruct(notaId: string, range?: LogRange): Promise<Uint8Array>;
  listMinted(filter?: { issuer?: string; resourceId?: string } & LogRange): Promise<MintedNota[]>;

  // Records
  getNota(notaId: string): Promise<NotaRecord | null>;
  getResource(resourceId: string): Promise<ResourceRecord | null>;
  headOf(resourceId: string, issuer: string): Promise<string>;
  canonicalOf(resourceId: string): Promise<string>;
  resolveAlias(alias: string): Promise<string>;
  aliasInfo(alias: string): Promise<AliasBinding | null>;
  isLive(notaId: string): Promise<boolean>;
  isVerifiable(notaId: string): Promise<boolean>;
  canonicalHeldByOther(notaId: string): Promise<boolean>;
  revoke(notaId: string): Promise<string>;

  // Identifiers
  computeNotaId(content: NotaContent): Promise<string>;
  hashNota(content: NotaContent): Promise<string>;
  computeResourceId(resourceType: number, chainId: number | bigint, identifier: string): string;
  computeResourceIdOnChain(
    resourceType: number,
    chainId: number | bigint,
    identifier: string
  ): Promise<string>;

  // Fees
  mintFee(): Promise<bigint>;
  aliasFee(): Promise<bigint>;

  // Resource types
  addResourceType(typeId: number, name: string): Promise<string>;      // governance
  removeResourceType(typeId: number): Promise<string>;                 // governance
  isValidResourceType(typeId: number): Promise<boolean>;
  getResourceTypeName(typeId: number): Promise<string>;
}

interface RegistryClientOptions {
  conformanceGate?: string;
  confirmations?: number;      // default 1
  chainId?: number;            // read from the provider when omitted
  pollingInterval?: number;    // milliseconds, default 1000
}

interface MintOptions {
  confirmations?: number;
  timeout?: number;            // milliseconds; default: wait indefinitely
}

interface LogRange {
  fromBlock?: number | bigint;             // default 0
  toBlock?: number | bigint | "latest";    // default "latest"
}
```

Explained in [Registry](registry.md).

## `VerificationClient` (`ntm.verification`)

```typescript
class VerificationClient {
  readonly address: string;
  constructor(address: string, provider: Provider, signer?: Signer);

  requestVerification(notaId: string, level: VerificationLevel): Promise<string>;
  submitAttestation(notaId: string, approved: boolean): Promise<string>;

  getAttestations(notaId: string): Promise<AttestationCounts>;
  getVerificationRequest(requestId: bigint | number): Promise<VerificationRequest | null>;
  getVerificationFee(level: VerificationLevel): Promise<bigint>;
  getQuorum(level: VerificationLevel): Promise<number>;
}

interface AttestationCounts {
  requestId: bigint;     // 0n when the file has no open request
  approvals: bigint;
  rejections: bigint;
  resolved: boolean;
}

interface VerificationRequest {
  requestId: bigint;
  notaId: string;
  level: VerificationLevel;
  requester: string;
  feeDeposited: bigint;
  approvals: bigint;
  rejections: bigint;
  resolved: boolean;
}
```

Explained in [Verification](verification.md).

## `StakingClient` (`ntm.staking`)

```typescript
class StakingClient {
  readonly address: string;
  constructor(address: string, provider: Provider, signer?: Signer);

  stake(amount: bigint): Promise<string>;
  requestUnstake(amount: bigint): Promise<string>;
  completeUnstake(): Promise<string>;
  claimRewards(): Promise<string>;

  getValidatorInfo(address: string): Promise<ValidatorInfo>;
  isValidator(address: string): Promise<boolean>;
  getTier(address: string): Promise<StakingTier>;
  getUnbondingRequests(address: string): Promise<UnbondingRequest[]>;
  getDailyVerificationsRemaining(address: string): Promise<bigint | null>;   // null: unlimited
  getTierMinimum(tier: StakingTier): bigint | null;                          // local lookup
  getSlashRate(tier: StakingTier): Promise<bigint>;                          // basis points
}
```

Explained in [Staking](staking.md).

## `GovernanceClient` (`ntm.governance`)

```typescript
class GovernanceClient {
  readonly address: string;
  constructor(address: string, provider: Provider, signer?: Signer);

  createLock(amount: bigint, duration: bigint | number): Promise<string>;
  increaseLockAmount(tokenId: bigint, amount: bigint): Promise<string>;
  extendLock(tokenId: bigint, newDuration: bigint | number): Promise<string>;
  withdraw(tokenId: bigint): Promise<string>;

  getLock(tokenId: bigint): Promise<VeNOTALock>;
  getLockIds(owner: string): Promise<bigint[]>;
  getLocks(owner: string): Promise<VeNOTALock[]>;
  getLockVotingPower(tokenId: bigint): Promise<bigint>;
  getVotingPower(owner: string): Promise<bigint>;
  getTotalVotingPower(): Promise<bigint>;
  getLockCount(): Promise<bigint>;
  getLockOwner(tokenId: bigint): Promise<string>;
}
```

Explained in [Governance](governance.md).

## `FeeClient` (`ntm.fee`)

`FeeClient` wraps `NotareumFeeManager`, which splits collected fees between a burn, the treasury, and validators. It does not set prices. Prices are read where they are charged: `ntm.registry.mintFee()` and `aliasFee()`, and `ntm.verification.getVerificationFee(level)`.

```typescript
class FeeClient {
  readonly address: string;
  constructor(address: string, provider: Provider, signer?: Signer);

  getFeeConfig(): Promise<FeeConfig>;
  getFeesCollected(feeType: FeeType): Promise<bigint>;
  getPendingReward(validator: string): Promise<bigint>;
  claimReward(): Promise<string>;

  setBurnRate(rate: bigint): Promise<string>;        // governance; at most 5,000 basis points
  setTreasuryRate(rate: bigint): Promise<string>;    // governance; at most 5,000 basis points
}

interface FeeConfig {
  burnRate: bigint;        // basis points
  treasuryRate: bigint;    // basis points
  treasury: string;
  burnAddress: string;
  pendingFees: bigint;     // collected and not yet distributed, in NOTA wei
}

enum FeeType {
  VERIFICATION = 0,
  ALIAS_REGISTRATION = 1,
  DISPUTE_BOND = 2,
}
```

> **Specified, not yet implemented.** The specification adds a fourth fee type, `MINT` (3), under which mint fees are accounted. The reference `NotareumFeeManager` and the SDK's `FeeType` define the first three only.

## Records and results

```typescript
interface NotaRecord {
  notaId: string;
  resourceId: string;
  issuer: string;
  metadataHash: string;
  supersedes: string;
  supersededBy: string;
  status: NotaStatus;
  level: VerificationLevel;
  controlProof: NotaControlProof;
  ruleset: number;
  mintedAt: number;
  expiresAt: number;
  updatedAt: number;
}

interface ResourceRecord {
  resourceId: string;
  resourceType: number;
  typeName: string | undefined;
  chainId: bigint;
  identifier: string;
  canonical: string;
}

interface AliasBinding {
  alias: string;
  resourceId: string;
  owner: string;
  notaId: string;
}

interface PreflightResult {
  ok: boolean;
  readyToSign: boolean;
  rule: number | null;
  ruleId: string | null;
  message: string | null;
  notaId: string;
  resourceId: string;
  controlProof: NotaControlProof | null;
}

interface MintFees {
  mintFee: bigint;
  aliasFee: bigint;
  total: bigint;
}

interface MintResult {
  notaId: string;
  resourceId: string;
  transactionHash: string;
  blockNumber: number;
  file: Uint8Array;
  nota: NotaFile;
  fileName: string;
}

interface MintedNota {
  notaId: string;
  resourceId: string;
  issuer: string;
  ruleset: number;
  controlProof: NotaControlProof;
  type: string;
  chain: { name: string; chainId: bigint; network: string };
  identifier: string;
  name: string;
  alias: string;
  description: string;
  issuerName: string;
  supersedes: string;
  issuedAt: number;
  expiresAt: number;
  blockNumber: number;
  transactionHash: string;
  logIndex: number;
}

interface ValidatorInfo {
  stakedAmount: bigint;
  tier: StakingTier;
  accuracyNumerator: bigint;
  accuracyDenominator: bigint;
  verificationCount: bigint;
  rewardsAccrued: bigint;
  dailyVerifications: bigint;
  lastResetDay: bigint;
}

interface UnbondingRequest {
  index: number;
  amount: bigint;
  releaseTime: bigint;
  claimed: boolean;
}

interface VeNOTALock {
  tokenId: bigint;
  amount: bigint;
  lockStart: bigint;
  lockEnd: bigint;
  votingPower: bigint;
}
```

## The file format types

```typescript
interface NotaContent {
  version: string;                 // "1.1"
  type: string;
  chain: { name: string; chainId: number; network: string };
  resource: { identifier: string; name: string; alias: string; description: string };
  issuer: { account: string; name: string; entityType: string };
  metadataHash: string;
  supersedes: string;
  issuedAt: number;
  expiresAt: number;
}

interface NotaDraft {
  content: NotaContent;
  metadata: Uint8Array | null;     // canonical metadata bytes
}

interface NotaSignature {
  scheme: "eip712-secp256k1" | "erc1271";
  signature: string;
  signer: string;                  // equals issuer.account
}

type NotaControlProof = "self" | "claimed";

interface NotaReceipt {
  registry: RegistryDeployment;
  notaId: string;
  resourceId: string;
  ruleset: number;
  controlProof: NotaControlProof;
  transactionHash: string;
  blockNumber: number;
  logIndex: number;
  mintedAt: number;
}

interface NotaStatusSnapshot {
  asOfBlock: number;
  asOfTime: number;
  status: "registered" | "pending" | "verified" | "disputed" | "revoked" | "superseded";
  level: "basic" | "enhanced" | "institutional" | "";
  requestId: number;
  approvals: number;
  rejections: number;
  transactionHash: string;
}

interface NotaFile {
  state: "unconfirmed";
  versionMinor: number;
  content: NotaContent;
  metadata: Record<string, unknown> | null;
  metadataBytes: Uint8Array | null;
  signature: NotaSignature;
  receipt: NotaReceipt;
  notaId: string;
  resourceId: string;
  signatureVerified: boolean;
  registryPinned: boolean;
  annexObjects: NotaAnnexObject[];
  statusSnapshot: NotaStatusSnapshot | null;
  fileHash: string;
  container: Container;
}

interface LegacyImport {
  document: LegacyNotaFile;        // the v1.0 document as parsed
  draft: NotaDraft;                // not signed, not minted
  issues: ConformanceIssue[];      // what stops the draft from being minted
  notes: string[];                 // what was changed while mapping
}

interface ConformanceIssue {
  rule: string;
  field: string;
  message: string;
}
```

`CreateNotaOptions` is listed in [.nota Files](nota-files.md#composing-a-draft). `NotaDraftInput` is the nested spelling of the same input: `type`, `chain`, `resource`, `issuer`, and the optional `metadata`, `supersedes`, `issuedAt`, and `expiresAt`.

## Reader states

```typescript
type NotaDisplayState = "invalid" | "unconfirmed" | "registered" | "socially-verified" | "warning";

interface NotaStanding {
  state: NotaDisplayState;
  label: string;
  notes: string[];
  confirmed: boolean;
  record: NotaRecord | null;
  status: NotaStatus | null;
  level: "basic" | "enhanced" | "institutional" | null;
  controlProof: NotaControlProof;
  expired: boolean;
  canonical: boolean | null;
  supersededBy: string | null;
}

interface RegistryEvidence {
  record: NotaRecord | null;
  canonical?: string;
  now?: number;
}

function deriveNotaStanding(file: NotaFile, evidence?: RegistryEvidence): NotaStanding
```

Pass `evidence` only after reading the record from a registry on your own pinned list. Without it the result is `unconfirmed`, however many annexes the file carries.

## Enums

```typescript
const ResourceType = {
  ADDRESS: 0,
  TRANSACTION: 1,
  CONTRACT: 2,
  IPFS: 3,
  NFT: 4,
  METADATA: 5,
} as const;

enum NotaStatus {
  REGISTERED = 0,     // minted; passed the gate; not socially verified
  PENDING = 1,        // a social verification request is open
  VERIFIED = 2,       // socially verified
  DISPUTED = 3,       // a content report is open
  REVOKED = 4,        // terminal
  SUPERSEDED = 5,     // replaced by a successor from the same issuer; terminal
}

enum VerificationLevel { BASIC = 0, ENHANCED = 1, INSTITUTIONAL = 2 }

enum StakingTier { NONE = 0, BASIC = 1, PROFESSIONAL = 2, ENTERPRISE = 3, INSTITUTIONAL = 4 }
```

`NOTA_STATUS_STRINGS` and `VERIFICATION_LEVEL_STRINGS` give the lowercase names used in `STAT` annex objects, in enum order.

## Mint flow building blocks

These are exported for applications that sign and send with something other than this SDK's clients. None of them needs a provider.

```typescript
function composeNotaDraft(input: NotaDraftInput): NotaDraft
function notaTypedData(content: NotaContent, registry: RegistryDeployment): NotaTypedData
function signatureFromWallet(
  raw: string,
  content: NotaContent,
  registry: RegistryDeployment,
  issuerHasCode: boolean
): NotaSignature
function mintArguments(draft: NotaDraft, signature?: NotaSignature | string): readonly [NotaStruct, string, string]
function toNotaStruct(content: NotaContent): NotaStruct

function findNotaMintedLog<L extends MintLog>(logs: readonly L[], registryAddress: string, notaId?: string): L | null
function decodeNotaMintedLog(log: MintLog): NotaMintedEvent
function summarizeNotaMintedLog(log: MintLog): MintedNota
function notaFileFromMintLog(log: MintLog, context: MintContext): Uint8Array
function suggestNotaFileName(content: NotaContent, notaId: string): string

const NOTA_MINTED_TOPIC: string
const GATE_RULES: Readonly<Record<number, { id: string; name: string; requirement: string }>>
function describeGateRule(rule: number): string

interface NotaTypedData {
  domain: { name: string; version: string; chainId: number; verifyingContract: string };
  types: Record<string, TypedDataField[]>;
  primaryType: "Nota";
  message: NotaContent;
}

interface MintContext {
  registry: RegistryDeployment;
  blockTimestamp: number | bigint;
  issuerHasCode: boolean;
}
```

`mintArguments` returns the arguments of `mint(nota, metadata, signature)` and of the gate's `check`, in order. Leave the signature out for an unsigned preflight. Releases after 2.0.0 throw a `NotaConformanceError` (rule G2) for a signature over 4,096 bytes.

## Format functions

The SDK bundles the reference implementation of the v1.1 format. Its functions are exported at the top level.

| Group | Exports |
|-------|---------|
| Files | `readNota`, `writeNota`, `appendAnnex`, `collapseAnnexes`, `extractMintedBody`, `reconstructFromMintEvent`, `hasNotaMagic` |
| Drafts and conformance | `composeNotaDraft`, `checkContent`, `validateContent`, `isConformingContent`, `checkIdentifier`, `checkAlias`, `checkDisplayString`, `computeMetadataHash`, `encodeMetadata` |
| Identifiers and signing | `computeNotaId`, `computeNotaResourceId`, `signNotaContent`, `verifyNotaSignature`, `recoverNotaSigner`, `notaDomain`, `NOTA_EIP712_TYPES`, `NOTA_EIP712_PRIMARY_TYPE` |
| Payloads | `buildSignature`, `buildReceipt`, `buildStatusSnapshot`, `deriveControlProof` |
| Legacy v1.0 documents | `importLegacyNota`, `isLegacyNotaDocument`, `parseLegacyNota`, `legacy` |
| Resource types | `resolveResourceTypeId`, `resolveResourceTypeString`, `isValidResourceType`, `registerResourceType` |

```typescript
function readNota(file: Uint8Array, options?: ReadNotaOptions): NotaFile
function appendAnnex(file: Uint8Array, objects: readonly NotaAnnexInput[]): Uint8Array
function collapseAnnexes(file: Uint8Array, fresh?: readonly NotaAnnexInput[]): Uint8Array
function extractMintedBody(file: Uint8Array): Uint8Array
function computeNotaId(content: NotaContent, registry: RegistryDeployment): string
function computeNotaResourceId(content: Pick<NotaContent, "type" | "chain" | "resource">): string
function signNotaContent(
  content: NotaContent,
  registry: RegistryDeployment,
  signer: NotaTypedDataSigner | string
): Promise<NotaSignature>
function verifyNotaSignature(content: NotaContent, registry: RegistryDeployment, signature: NotaSignature): boolean
function checkContent(content: unknown, options?: { requireNfc?: boolean }): ConformanceIssue[]

interface ReadNotaOptions {
  trustedRegistries?: readonly RegistryDeployment[];
}
```

`checkIdentifier`, `checkAlias`, and `checkDisplayString` return `null` when the value conforms and a message when it does not. They suit form validation before `compose`.

## Constants

| Constant | Value |
|----------|-------|
| `NOTA_SCHEMA_VERSION` | `"1.1"` |
| `NOTA_MIME_TYPE` | `"application/vnd.notareum.nota"` |
| `NOTA_LEGACY_MIME_TYPE` | `"application/vnd.notareum.nota+json"`, for v1.0 JSON documents only |
| `NOTA_FILE_EXTENSION` | `".nota"` |
| `NOTA_ZERO_HASH` | 32 zero bytes: the empty value of `metadataHash` and `supersedes` |
| `NOTA_MAX_FILE_BYTES` | 65,536 |
| `NOTA_MAX_METADATA_BYTES` | 32,768 |
| `NOTA_MAX_SIGNATURE_BYTES` | 4,096. Added after 2.0.0 |
| `NOTA_FIELD_BYTE_LIMITS` | The UTF-8 byte limit of each content-layer string |
| `MINT_WINDOW_SECONDS` | 86,400 (24 hours) |
| `MAX_CLOCK_SKEW_SECONDS` | 900 (15 minutes) |

## Errors

| Error | Thrown when | Members |
|-------|-------------|---------|
| `SignerRequiredError` | A write method is called without a signer. | |
| `ConfigurationError` | A method needs a registry or an issuer that was not configured. | |
| `ContractCallError` | A contract call failed for a reason other than a gate rule. | `contractMethod`, `revertName`, `revertArgs`, and the original error as `cause` |
| `ConformanceFailedError` | The gate or the registry reverted with `ConformanceFailed(rule)`. | `rule` (1 to 13), `ruleId`, `requirement` |
| `NotaConformanceError` | Content the gate would refuse, found locally, or a payload that does not match its schema. | `rule`, `field` |
| `NotaContainerError` | The strict reader rejected a file. | `code`, `offset`, `rule` |
| `NotaSignatureError` | Signing failed, a signature is malformed, or the signer is not the issuer. | |
| `UntrustedRegistryError` | A file names a registry that is not pinned. | `registry` |
| `NotaNotFoundError` | No record, or no `NotaMinted` event, exists for a `notaId`. | `notaId` |
| `NotaParseError` | Input given to the legacy import is not a v1.0 JSON document. | |
| `CanonicalJsonError` | A value cannot be serialized as, or bytes are not, canonical JSON. | `reason` |
| `NotaValidationError` | Base class of `NotaConformanceError`. | `field` |
| `ResourceNotFoundError` | Exported for compatibility. No 2.x client throws it: `getNota` and `getResource` return `null`. | `resourceId` |

`NotaContainerError.code` is one of `BAD_MAGIC`, `LEGACY_DOCUMENT`, `UNSUPPORTED_VERSION`, `BAD_FLAGS`, `BAD_CRC`, `BAD_TRAILER`, `BAD_DIGEST`, `BAD_SIZE`, `TRUNCATED`, `TRAILING_DATA`, `GAP`, `OVERLAP`, `XREF_MISMATCH`, `BAD_OBJECT_TYPE`, `BAD_OBJECT_NUMBER`, `UNKNOWN_CRITICAL_TYPE`, `MISPLACED_OBJECT`, `BAD_OBJECT_ORDER`, `MISSING_OBJECT`, `DUPLICATE_OBJECT`, `EMPTY_ANNEX`, `NON_CANONICAL_JSON`, `BAD_PAYLOAD`, `CONTENT_SAFETY`, or `SIZE_LIMIT`.

When a revert is one of the protocol's custom errors, `ContractCallError.revertName` holds its name, for example `NotVerifiable`, `AlreadyPendingVerification`, `NotIssuer`, `InvalidStatusTransition`, `CanonicalSlotTaken`, or the token's `ERC20InsufficientAllowance`. See [Error Codes](../../reference/error-codes.md).

## ABIs

```typescript
import {
  NotareumNotaRegistryABI,
  NotareumConformanceGateABI,
  NotareumVerificationEngineABI,
  NotareumValidatorStakingABI,
  NotareumSlashingManagerABI,
  NotareumFeeManagerABI,
  NotareumNOTATokenABI,
  NotareumVeNOTAABI,
  NotareumAccessManagerABI,
} from "@notareum/sdk";
```

All nine are `as const` ABIs. Use them with ethers, viem, or wagmi for anything the clients do not wrap, such as approving NOTA or filing a dispute.

## Specified, not yet implemented

The specification states rules that the reference contracts, and therefore this SDK, do not carry yet. The pages describe the specification and mark each gap.

| Rule in the specification | State in the SDK |
|---------------------------|------------------|
| Request expiry: `deadline`, `expireRequest`, `requestTimeout` | No method. `VerificationRequest` has no `deadline`. |
| Signature capped at 4,096 bytes (gate rule G2) | Not enforced by the gate or by the bundled reader. |
| `ROLE_GATE_ADMIN` for `setConformanceGate`, with a 7-day delay | The contracts use `ROLE_PROTOCOL_ADMIN`. The SDK does not wrap the call. |
| Content reports: `reportNota`, `respondToReport`, `resolveReport`, `dismissReport` | Absent from `NotareumSlashingManager` and from the SDK. |
| Fee type `MINT` | `FeeType` has three members. |

## Related pages

- [Getting Started](getting-started.md)
- [.nota Files](nota-files.md)
- [Registry](registry.md)
- [Verification](verification.md)
- [Staking](staking.md)
- [Governance](governance.md)
- [Migrating from 1.x](migrating-from-1x.md)
- [Error Codes](../../reference/error-codes.md)
