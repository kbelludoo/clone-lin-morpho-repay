# clone-lin-morpho-repay

Experimental **LIN** clone of Morpho Blue `repay` leftover
(uint64-scale market-created leftover of `lastUpdate != 0`, exactly-one-zero leftover of
`xor(iszero(assets), iszero(shares))`, onBehalf leftover of `!= 0`, then `toSharesDown` /
`toAssetsUp` without `VIRTUAL_SHARES` on **borrow** totals, then subtract shares and
`UtilsLib.zeroFloorSub` of `totalBorrowAssets`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - `src/libraries/SharesMathLib.sol` sha256 `8d7dc6065843ca48db9b2fa4f9482a24f2decdc851fd3fc46ba44349588c5cdb` blob `c8e100827f4f499ea1d22e5eaf19c4bb142cf536` (MIT)
  - `src/libraries/UtilsLib.sol` sha256 `481ea38f0e9f887299c4d35e1f0d8cdfcf795f805b6219d745eb052fdee234c7` blob `ab1a67ca957d05bcd21b535b579fa8783d0b6025` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_repay.lin`](src/lin_morpho_repay.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_repay_c11.c`](test/oracles/morpho_repay_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_repay_kernel.c`](test/oracles/morpho_repay_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_repay/` and `make morpho-repay-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/lastUpdate/IERC20/safeTransferFrom/_accrueInterest/onMorphoRepay/VIRTUAL_SHARES. Not a production Morpho Blue repay.

Named goldens (uint64-scale leftover of `repay`):

| id | inputs | result |
|---|---|---|
| created(0) | leftover of lastUpdate==0 | **0** |
| created(1) | leftover of market exists | **1** |
| exactly(1000,0) | leftover of assets path | **1** |
| exactly(0,1000) | leftover of shares path | **1** |
| exactly both/none | leftover of INCONSISTENT_INPUT | **0** |
| onb(0) | leftover of ZERO_ADDRESS | **0** |
| shares_down(1000,20000,20000) | leftover of 1:1 floor | **1000** |
| shares_down(1000,20000,10000) | leftover of 2:1 floor | **500** |
| shares_down(1,20000,3000) | leftover of dust floor | **0** |
| assets_up(1,20000,3000) | leftover of ceil(20000/3000) | **7** |
| zfs(20000,1000) | leftover of x>y | **19000** |
| zfs(20000,20001) | leftover of assets may exceed tba by 1 | **0** |
| next assets 1000 | leftover of zfs 1:1 | **19000/19000** |
| dust next | leftover of 0-share donation | **19999/3000** |
| overpay 101 into 100/1 | leftover of zfs wipe | **0/0** |
| empty/inconsistent/WAD/I64MIN | leftover of uint256/VIRTUAL | **ok=0** |

`lastUpdate`, assets/shares, onBehalf, tba, tbs and pos are function arguments
(Solidity uses `market[id].lastUpdate`, `UtilsLib.exactlyOneZero` Yul,
`SharesMathLib.toSharesDown`/`toAssetsUp` with VIRTUAL_SHARES=1e6, IERC20
`safeTransferFrom`, `IMorphoRepayCallback.onMorphoRepay` and `_accrueInterest`
before transfer). Distinct from SharesMathLib leftover as standalone, `supply`
leftover (`clone-lin-morpho-supply`: same floor/ceil but add on supply),
`borrow` leftover (`clone-lin-morpho-borrow`: ceil/floor opposite then add),
`withdraw` leftover (`clone-lin-morpho-withdraw`: ceil/floor then subtract on
supply), `setFee` leftover (`clone-lin-morpho-setfee`), `_accrueInterest` leftover
(`clone-lin-morpho-accrue`), liquidate leftover LIF/isHealthy/seize
(`clone-lin-morpho-liq`), and liquidate leftover bad-debt (`clone-lin-morpho-baddebt`).

## Reproduce proofs (in lin-open)

```
make morpho-repay-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`lastUpdate` / IERC20 / `safeTransferFrom` / `onMorphoRepay` /
`_accrueInterest` / `VIRTUAL_SHARES`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
