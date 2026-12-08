# groth16_verifier: issue #26 source review

Reviewed 2026-12-08 (Asia/Shanghai). Scope: [issue #26](https://github.com/RetricSu/community-scripts/issues/26) (the same entry was already flagged as new in [flow/docs/SOURCE_DRIFT_19.md](../../docs/SOURCE_DRIFT_19.md)).

## 结论 / Decision

上游 `06a6ba8` 只改了 `script/crates/verifier-core/src/lib.rs`：把 Groth16 配对检查写成一次乘积
`e(A,B)·e(-α,β)·e(-X,γ)·e(-C,δ) = 1`（四个 Miller loop、一次 final exponentiation，README 周期表约省 20.65M cycles），
并把 `Bn254::multi_pairing` 换成 `multi_miller_loop` + `final_exponentiation(..).ok_or(..)`，避免 panic=abort 下 abort；
在累加 X 之前新增对**解码后**公开输入个数的显式检查（`PublicInputCountMismatch`）。`ckb-script`、`wire-decode`、schema、`.mol` 未变。

testnet 部署是 `data1`（不是 type id，不能原地升级），链上仍是 `0x8e849c96…a75e:0`，data hash `0xc884d0c2…` 未变。
没有证据表明 `06a6ba8` 已部署。保留记录的源码 pin `e969ad15` 与部署；以 `source.upstream_review` 记录截至 `06a6ba8` 的审阅。
本页解码器本来就不检查配对（NOT_CHECKED），页面约束不变。

Upstream `06a6ba8` changes only `script/crates/verifier-core/src/lib.rs`: the Groth16 pairing check becomes one product
`e(A,B)·e(-α,β)·e(-X,γ)·e(-C,δ) = 1` (four Miller loops, one final exponentiation; the README cycle table drops by ~20.65M cycles),
`Bn254::multi_pairing` is replaced by `multi_miller_loop` + `final_exponentiation(..).ok_or(..)` so a `None` is a clean error instead of an abort under panic=abort,
and an explicit check of the **decoded** public-input count (`PublicInputCountMismatch`) is added before accumulating X. `ckb-script`, `wire-decode`, the schema and `.mol` are unchanged.

The testnet deployment is `data1` (not a type id, so not upgradable in place) and is still `0x8e849c96…a75e:0` with data hash `0xc884d0c2…` unchanged.
Nothing shows `06a6ba8` was deployed. Retain the recorded source pin `e969ad15` and the deployment; record a review through `06a6ba8` in `source.upstream_review`.
This page's decoder does not check the pairing (NOT_CHECKED), so the page constraints are unchanged.

- Described/deployment source: `e969ad154ea2c00df57f68238ddfbcbc9ceb1419` (unchanged).
- Reviewed upstream: `06a6ba8db1704b2838306e753cbaeaa678743baf`. This is **not** a deployment or reproducible-build pin.
- Upstream open PR [#4](https://github.com/CECILIA-MULANDI/groth16-ckb/pull/4) (reproducible Docker builds, canonical `code_hash 0xa682feb0…`) is not merged and is not a deployment.
- Existing deployment, cell_dep and binary verification status (`unverified`) are retained.
- Evidence:
  - https://github.com/CECILIA-MULANDI/groth16-ckb/commit/06a6ba8db1704b2838306e753cbaeaa678743baf
  - https://github.com/CECILIA-MULANDI/groth16-ckb/compare/e969ad154ea2c00df57f68238ddfbcbc9ceb1419...06a6ba8db1704b2838306e753cbaeaa678743baf

## Exact tracked source trees

### recorded source `e969ad154ea2c00df57f68238ddfbcbc9ceb1419`

```text
100644 blob d7ba3a7fafc944294ba5515eda954da342be06a2	schemas/groth16.mol
100644 blob bd61f05c48aef20880c6e81b682c3ca3f88f1254	script/crates/ckb-script/src/main.rs
100644 blob 5707f21b7db33ad7e212c031b7325ba32bddbcf9	script/crates/groth16-schema/src/generated.rs
100644 blob 90bb2d9c3cbd4f5b98e21d091ba0db5d59c6a28e	script/crates/groth16-schema/src/lib.rs
100644 blob 73ebb848823d5bd46670c1be528617cf1a50c603	script/crates/verifier-core/src/lib.rs
100644 blob 19471ef8a7bcd438e1fed0832aca9095d00f9e7a	script/crates/wire-decode/src/lib.rs
```

### reviewed upstream `06a6ba8db1704b2838306e753cbaeaa678743baf`

```text
100644 blob d7ba3a7fafc944294ba5515eda954da342be06a2	schemas/groth16.mol
100644 blob bd61f05c48aef20880c6e81b682c3ca3f88f1254	script/crates/ckb-script/src/main.rs
100644 blob 5707f21b7db33ad7e212c031b7325ba32bddbcf9	script/crates/groth16-schema/src/generated.rs
100644 blob 90bb2d9c3cbd4f5b98e21d091ba0db5d59c6a28e	script/crates/groth16-schema/src/lib.rs
100644 blob 22e10e59659c4cc04d3de140e40dbc6fe5acd38c	script/crates/verifier-core/src/lib.rs
100644 blob 19471ef8a7bcd438e1fed0832aca9095d00f9e7a	script/crates/wire-decode/src/lib.rs
```
