## RUNBOOK - Grant pauser role and revoke unused relayer roles

> Expected hashes: [`COORDINATOR-HASH-TABLE.md`](./COORDINATOR-HASH-TABLE.md)

One timelock operation on the v3 `AccessManager`, via Safe → TimelockController (72h). It carries a single `multicall` with six sub-calls:

- grants `PAUSER_ROLE` (`2`) to two Cosmos Labs Korea operators, so the bridge can be paused immediately if an urgent issue hits Eureka. The role is manager-wide: it gates `pause()` on both `ICS20Transfer` and `ICS27GMP` (the router has no pause);
- revokes `RELAYER_ROLE` (`1`) from the four relayer addresses that Cosmos Labs Korea does not operate.

`UNPAUSER_ROLE` is not touched: unpausing stays with the gov Safe (4 of 7). The five existing pausers keep their role.

### Pauser grants

| #   | Address                                      | Owner                      | Ownership proof        |
| --- | -------------------------------------------- | -------------------------- | ---------------------- |
| 1   | `0x74B670fc5E514a7b69A896a62F7d0501e0199743` | Sungrak, Cosmos Labs Korea | Signed message (below) |
| 2   | `0x115CBAe18554F69C63c60d0A9Ee220377f364314` | Yongjoo, Cosmos Labs Korea | Signed message (below) |

- Each key owner signed `eureka-ops grant-pauser-role 2026-12-09` (EIP-191) out-of-band. Anyone can re-check (expect `Validation succeeded`):
  ```bash
  cast wallet verify --address 0x74B670fc5E514a7b69A896a62F7d0501e0199743 "eureka-ops grant-pauser-role 2026-12-09" \
  0xb06736f9d5a28b4a624f36f3eb8f93f1afab4dc0a90395ba046b9b9b78072dee499c21889e4dc0247c24c7712e99be447ed0e579d8bf7d71485a5d76948005ad1b
  cast wallet verify --address 0x115CBAe18554F69C63c60d0A9Ee220377f364314 "eureka-ops grant-pauser-role 2026-12-09" \
  0x1d8e15ad1ef2a50ae04b7c8699cffd73593761a8a6841416654aa7eb4a9913a86aaebc81d21d7efc63990a0a93cd405b2a07589fd7bc487cb7e271758fca09871b
  ```
- Both are EOAs and hold no AccessManager role as of 2026-12-09.

### Relayer revocations

Six addresses hold `RELAYER_ROLE` as of 2026-12-09 (every `RoleGranted`/`RoleRevoked` event for role 1 since the AccessManager deploy block `25342261`: six grants, no revokes).

| Address                                      | Status                                                   | nonce on 2026-12-09 | Action |
| -------------------------------------------- | -------------------------------------------------------- | ------------------: | ------ |
| `0xb658883895f832043AB47737506637CC458506F7` | Cosmos Labs Korea relayer (dev), granted 2026-11-12      |                  45 | keep   |
| `0x0B7417A4491B46fb3C40134Fe6E3f7c75321f464` | Cosmos Labs Korea relayer (prod), granted 2026-11-12     |                 271 | keep   |
| `0xC4C09A23dDBd1fF0f313885265113F83622284C2` | Former Skip relayer, no transactions in the last 7 days  |               11974 | revoke |
| `0x4bc16fEC05B2D9Fa72AdE54BB25A464a20D0D49b` | Former Skip relayer, no transactions in the last 30 days |                 137 | revoke |
| `0xACf94C35456413F9F1FCe1aE8A0412Dd6D6B40D7` | Never used                                               |                   0 | revoke |
| `0xeB128b9893aDCf2F6C6305160e57b7Beab9A09AF` | Never used                                               |                   0 | revoke |

After execution the only relayers are the two Cosmos Labs Korea addresses. Re-granting a revoked relayer takes another 72h.

### Signer setup

Signers need `.eureka-env` pointing at mainnet (`EUREKA_ENVIRONMENT=mainnet`, `EUREKA_CHAIN=1`, `ETH_RPC`). See [`runbooks/env-setup.md`](../../env-setup.md).

### Preconditions

Before proposing both transactions (nonces 31 and 32):

- Safe `nonce()` is `31` and the Safe transaction queue is empty.
  ```bash
  cast call 0x7B96CD54aA750EF83ca90eA487e0bA321707559a "nonce()(uint256)" --rpc-url $ETH_RPC   # 31
  ```
- Both ownership proofs above are recorded and verify.
- The operation branch is pushed to `cosmos/eureka-ops` (signers pull it from there).

Before executing nonce 32 (it is pre-signed), the facilitator re-checks:

- The op is ready. The Safe holds CANCELLER, so do not assume it is still pending:
  ```bash
  TL=0xb3999B2D30dD8c9faEcE5A8a503fAe42b8b1b614
  cast call $TL "isOperationReady(bytes32)(bool)" 0x7a62c437242b85c68e0bbf1c993259038c977968ff4a2274a9d50f3160e784eb --rpc-url $ETH_RPC   # true
  ```
- The two Cosmos Labs Korea relayers are relaying every light client on their own, and nothing still depends on the four addresses being revoked.

### Runbook

1. The facilitator proposes both transactions (schedule 31, execute 32) to the Safe at once, so signers can sign everything in one round. Then the facilitator sends signers the operation branch name.
   ```bash
   T=runbooks/operations/2026-12-09-grant-pauser-revoke-relayer/COORDINATOR-HASH-TABLE.md
   TL=0xb3999B2D30dD8c9faEcE5A8a503fAe42b8b1b614
   for n in 31 32; do
     ETH_KEYSTORE_ACCOUNT=<keystore_account> just safe-propose $TL $(grep "^$n|" $T | cut -d'|' -f6) $n 0
   done
   ```
   The signer is a foundry keystore account here; use `LEDGER=1` instead for a hardware wallet. It must be a Safe owner or a registered proposer delegate of the Safe.
2. Signers should run `git pull && git checkout operation/1209-grant-pauser-revoke-relayer`.
3. The signers independently rebuild the timelock calldata. The existing `timelock-grant-role` / `timelock-revoke-role` recipes take one account each, so this operation is rebuilt with `cast`:
   ```bash
   AM=0x3fa3f45acE1645614c80679AeEcE0A82A93c77Ec
   Z=0x0000000000000000000000000000000000000000000000000000000000000000
   CALLS=$(cast calldata "grantRole(uint64,address,uint32)" 2 0x74B670fc5E514a7b69A896a62F7d0501e0199743 0)
   CALLS=$CALLS,$(cast calldata "grantRole(uint64,address,uint32)" 2 0x115CBAe18554F69C63c60d0A9Ee220377f364314 0)
   CALLS=$CALLS,$(cast calldata "revokeRole(uint64,address)" 1 0xC4C09A23dDBd1fF0f313885265113F83622284C2)
   CALLS=$CALLS,$(cast calldata "revokeRole(uint64,address)" 1 0x4bc16fEC05B2D9Fa72AdE54BB25A464a20D0D49b)
   CALLS=$CALLS,$(cast calldata "revokeRole(uint64,address)" 1 0xACf94C35456413F9F1FCe1aE8A0412Dd6D6B40D7)
   CALLS=$CALLS,$(cast calldata "revokeRole(uint64,address)" 1 0xeB128b9893aDCf2F6C6305160e57b7Beab9A09AF)
   INNER=$(cast calldata "multicall(bytes[])" "[$CALLS]")
   SCHEDULE=$(cast calldata "schedule(address,uint256,bytes,bytes32,bytes32,uint256)" $AM 0 $INNER $Z $Z 259200)
   EXECUTE=$(cast calldata "execute(address,uint256,bytes,bytes32,bytes32)" $AM 0 $INNER $Z $Z)
   ```
4. The signers verify the schedule transaction (nonce 31) by:
   1. Running `just get_safe_hashes 31 $SCHEDULE 0xb3999B2D30dD8c9faEcE5A8a503fAe42b8b1b614` and checking that the hashes match [`COORDINATOR-HASH-TABLE.md`](./COORDINATOR-HASH-TABLE.md).
   2. Checking offline that the published payload decodes to exactly the six sub-calls listed in the table:
      ```bash
      bash scripts/signer-verify.sh 31 --table runbooks/operations/2026-12-09-grant-pauser-revoke-relayer/COORDINATOR-HASH-TABLE.md
      ```
5. The schedule is executed once it reaches threshold. The 72h delay starts at the schedule execution block.
6. In the same round, the signers **pre-sign** the execute transaction (nonce 32) by repeating step 4 with `$EXECUTE` and nonce `32`.
7. The facilitator collects signatures from the signers on Gnosis Safe
   - ** (!!) The signers should verify the Tenderly simulation from the Gnosis Safe UI. They should make sure that the domainHash (`0xcd4a05648a591f364a67b3bfbe2d94da94158225e8137df3cd869dc877fcaa67`) matches what they are seeing in the blind-signing window on their hardware wallet**
   - **The simulation of nonce 32 is expected to FAIL at signing time.** Timelock `execute` only succeeds once the op is `Ready` (schedule executed + 72h elapsed). Until then it reverts with `TimelockUnexpectedOperationState(opId, 0x…04)`, and the Safe surfaces this as `GS013`. Sign only if the trace's opId is `0x7a62c437…60e784eb` and `signer-verify.sh` passes. Any other error (e.g. `GS026`, an AccessManager revert, a different opId) → do not sign; report it.
   - Executing 32 early is harmless: the Safe tx reverts as a whole and the nonce is not consumed.
   - While 32 is pending, the Safe nonce stays at 32. Any other gov-Safe tx in that window (including a timelock `cancel`) must replace nonce 32, which invalidates the pre-signed execute.
8. **After the 72h delay**, and after the preconditions above pass, the facilitator executes 32 from the Safe UI. Its simulation should now succeed.
   - If the Safe UI does not offer **Execute** to the facilitator's wallet (e.g. a proposer delegate that is not an owner), execute directly on-chain instead. Safe v1.4.1 `execTransaction` only checks the owner signatures, not `msg.sender` (no guard is set on this Safe), so any funded EOA can submit a fully-signed tx. Signatures must be concatenated in ascending owner-address order, otherwise it reverts with `GS026`. Replace `--account <keystore_account>` with `--ledger` for a hardware wallet:
     ```bash
     SAFE=0x7B96CD54aA750EF83ca90eA487e0bA321707559a
     ZERO=0x0000000000000000000000000000000000000000
     H=0xfe56bf74936b94f21013e9b6a6e774b368b50ca2da92cc3fd2476cd1b63fe6ca   # nonce 32
     TX=$(curl -sSL -H "Authorization: Bearer $SAFE_API_KEY" "https://api.safe.global/tx-service/eth/api/v1/multisig-transactions/$H/")
     SIGS=$(jq -r '.confirmations | sort_by(.owner | ascii_downcase) | map(.signature[2:]) | "0x" + join("")' <<< "$TX")
     cast send $SAFE "execTransaction(address,uint256,bytes,uint8,uint256,uint256,uint256,address,address,bytes)" \
       "$(jq -r .to <<< "$TX")" 0 "$(jq -r .data <<< "$TX")" 0 0 0 0 $ZERO $ZERO "$SIGS" \
       --account <keystore_account> --rpc-url $ETH_RPC
     ```
     Before sending, check that `jq -r .data <<< "$TX"` equals the nonce 32 payload in [`COORDINATOR-HASH-TABLE.md`](./COORDINATOR-HASH-TABLE.md) and that `jq '.confirmations | length' <<< "$TX"` is at least `4`.
9. After execution, the facilitator verifies the result:
   ```bash
   AM=0x3fa3f45acE1645614c80679AeEcE0A82A93c77Ec
   for a in 0x74B670fc5E514a7b69A896a62F7d0501e0199743 0x115CBAe18554F69C63c60d0A9Ee220377f364314; do
     cast call $AM "hasRole(uint64,address)(bool,uint32)" 2 $a --rpc-url $ETH_RPC   # true 0
   done
   for a in 0xC4C09A23dDBd1fF0f313885265113F83622284C2 0x4bc16fEC05B2D9Fa72AdE54BB25A464a20D0D49b 0xACf94C35456413F9F1FCe1aE8A0412Dd6D6B40D7 0xeB128b9893aDCf2F6C6305160e57b7Beab9A09AF; do
     cast call $AM "hasRole(uint64,address)(bool,uint32)" 1 $a --rpc-url $ETH_RPC   # false 0
   done
   for a in 0xb658883895f832043AB47737506637CC458506F7 0x0B7417A4491B46fb3C40134Fe6E3f7c75321f464; do
     cast call $AM "hasRole(uint64,address)(bool,uint32)" 1 $a --rpc-url $ETH_RPC   # true 0
   done
   ```
10. The facilitator submits and merges a pull request to `eureka-ops` that:
    - adds both pauser addresses to `.accessManagerRoles.pausers` and `.ics20Transfer.pausers` in `deployments/mainnet/1.json`;
    - removes the four revoked addresses from `.accessManagerRoles.relayers` and `.ics26Router.relayers`, leaving the two Cosmos Labs Korea relayers;
    - adds a `RECORD.md` in this folder with the schedule/execute tx hashes.

Then runs the role validation (requires an archive RPC):

```bash
ETH_RPC=$ETH_RPC python3 scripts/validate-v3-roles.py mainnet 1
```

### Rollback

- Wrong address found after schedule, before execute: the Safe cancels the op with timelock `cancel(bytes32 id)` (Safe holds CANCELLER). The six sub-calls are one op, so they are cancelled together.
- Undo after execution: `just timelock-grant-role` / `just timelock-revoke-role` with `schedule|execute`, the same Safe → timelock flow, also 72h.

## Relevant addresses

- Gnosis Safe - `0x7B96CD54aA750EF83ca90eA487e0bA321707559a` (threshold 4 of 7)
- Timelock address (can be confirmed by running `just info-env`) - `0xb3999B2D30dD8c9faEcE5A8a503fAe42b8b1b614`
- AccessManager [`0x3fa3f45acE1645614c80679AeEcE0A82A93c77Ec`](https://etherscan.io/address/0x3fa3f45acE1645614c80679AeEcE0A82A93c77Ec)
- Contracts a pauser can pause (`pause()` is wired to role `2` on both):
  - ICS20Transfer proxy [`0xa348CfE719B63151F228e3C30EB424BA5a983012`](https://etherscan.io/address/0xa348CfE719B63151F228e3C30EB424BA5a983012)
  - ICS27GMP proxy [`0xbebd14A66052d7dc6BDc05e7328E4fEC0a9e3B0e`](https://etherscan.io/address/0xbebd14A66052d7dc6BDc05e7328E4fEC0a9e3B0e)
- Nonce for this operation's `schedule` transaction - `31`
- Nonce for this operation's `execute` transaction - `32`
- Timelock operation id (predecessor 0, salt 0) - `0x7a62c437242b85c68e0bbf1c993259038c977968ff4a2274a9d50f3160e784eb`
