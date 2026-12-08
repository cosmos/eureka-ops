# Operation record — grant RELAYER_ROLE (2026-10-12)

- **Procedure:** [`RUNBOOK.md`](./RUNBOOK.md) · **Hashes:** [`COORDINATOR-HASH-TABLE.md`](./COORDINATOR-HASH-TABLE.md)
- **Status:** COMPLETE on mainnet (chain `1`). Both relayers hold `RELAYER_ROLE` (`1`): `hasRole` → `true 0`.
- **Deployment record:** both addresses added to `.accessManagerRoles.relayers` and `.ics26Router.relayers` in `deployments/mainnet/1.json`.

## Transactions

Gov Safe `0x7B96CD54aA750EF83ca90eA487e0bA321707559a` → Timelock `0xb3999B2D30dD8c9faEcE5A8a503fAe42b8b1b614`. Each tx carried 4/4 confirmations and succeeded (`status 1`); receipts emit `CallScheduled` (27, 28) / `CallExecuted` (29, 30) for the expected opIds.

- 27, 28 submitted by Safe owner `0x64ACC525DC35ebca8345fDF6e2A70D012a17740A`.
- 29, 30 submitted by non-owner `0x74B670fc5E514a7b69A896a62F7d0501e0199743` via direct `execTransaction` (RUNBOOK step 8 fallback), after the 72h delay.

| nonce | action | grantee | safeTxHash | tx hash | block | time (UTC) |
|------:|--------|---------|------------|---------|------:|------------|
| 27 | schedule | Dev `0xb658883895f832043AB47737506637CC458506F7` | `0x200aabd56511e92b8f62cdbaa3da6e8176442a7fa960fcb3972039e1ebc2eac2` | [`0xfd8d1e99…62a84e`](https://etherscan.io/tx/0xfd8d1e99e10ff0d5f3ccaf74750adb71d2c2e02589bb73a9d5ccdd77aa62a84e) | 26374825 | 2026-11-09 04:05:11 |
| 28 | schedule | Prod `0x0B7417A4491B46fb3C40134Fe6E3f7c75321f464` | `0x4844ec6181e00f7665f6a2d53394067109a692f736ddd85934a6568a60ca3bde` | [`0x98b7f1aa…1a3c85`](https://etherscan.io/tx/0x98b7f1aaae820be0849f1120e586b519f07621bc79a14d50d35a134c621a3c85) | 26374830 | 2026-11-09 04:06:11 |
| 29 | execute | Dev `0xb658883895f832043AB47737506637CC458506F7` | `0x785f12df956363afa963d152eab4f9683a846b49378ca9fc1168b0d87cc47291` | [`0x37a252d2…5ff6d6b1`](https://etherscan.io/tx/0x37a252d2ca6329458dfdadd56de9f5e7f6ad958f0b7e164dcc44dcdb5ff6d6b1) | 26396601 | 2026-11-12 04:54:23 |
| 30 | execute | Prod `0x0B7417A4491B46fb3C40134Fe6E3f7c75321f464` | `0x33412c9c310ab735ecf231fc3d1f048df732306e3c943b6ce6948b8e0c033a91` | [`0x1afa47c8…65393386`](https://etherscan.io/tx/0x1afa47c819e1e04a9d7783c33189cc6dfd2c588f9b9effd9e65cd39965393386) | 26396606 | 2026-11-12 04:55:23 |

## Verification

```bash
AM=0x3fa3f45acE1645614c80679AeEcE0A82A93c77Ec
cast call $AM "hasRole(uint64,address)(bool,uint32)" 1 0xb658883895f832043AB47737506637CC458506F7 --rpc-url $ETH_RPC   # true 0
cast call $AM "hasRole(uint64,address)(bool,uint32)" 1 0x0B7417A4491B46fb3C40134Fe6E3f7c75321f464 --rpc-url $ETH_RPC   # true 0
ETH_RPC=$ETH_RPC python3 scripts/validate-v3-roles.py mainnet 1   # needs an archive RPC (scans events from the AccessManager deploy block)
```
