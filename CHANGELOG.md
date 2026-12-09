# Changelog

## [Unreleased]

### Security
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock 2 個、他の依存は動かしていない)
- serde_json を 1.0.157 へ (RUSTSEC-2026-0649 / RUSTSEC-2026-0650、Cargo.lock 2 個、他の依存は動かしていない)

### Changed
- CI: 公開文の検査 (`scripts/public_text.sh` / `.github/workflows/public-text.yml` / `scripts/test_public_text.py`) を ALICE-Audit の版にそろえ、検査器の pin を ALICE-Law a5824065 に上げた 枝の最初の push はその push が新しく公開する commit だけを読む
- CI: 公開する文面の検査 (`Public text` workflow、`scripts/public_text.sh`) を追加 ALICE-Law の `scripts/public_text_check.py` を `.github/public-text-pin` の revision で取得し、SHA-256 が一致した時だけ使って、HEAD の全 tracked file (path と本文) と送った commit (message・追加行・追加 path) を読む 何も比較できなければ失敗する preflight でも走る

### Fixed
- `SignalBridge::tick`: 時刻が戻った時や止まった時に速度制限が効かず一気に動いていた 制限に使う時間は 1 つ前の tick から進んだ分だけにし、時刻が戻った tick は動かず次はそこから数える 1 tick で使う時間は STALE_THRESHOLD_SECS (0.5 秒) までで、長い間が空いても 1 tick で全距離を動かない これより間隔の長い呼び出し元は speed_limit より遅く動く 時計が 0 以下でも制限が効き、最初の tick だけ制限なしで目標へ動く `speed_limit` が無限大なら常に制限なし
- `SignalBridge`: 重みの合計が 1e-10 未満だと全部 0 扱いになり出力が `min` に落ちていた 重みが全部ちょうど 0 の時だけ平均なしとする 重みの合計が overflow する時の平均は、逆数を掛ける形から最大の重みで割る形に変えたので下位の bit が変わる

## [0.2.0] - 2026-11-06

### Security
- CI: 何もしない composite action `.github/actions/alice-stubs` (sibling の path 依存が 0 なので echo するだけ) と、それを呼ぶ 6 個の step を削除した
- tokio を 1.53.3 に上げる (RUSTSEC-2026-0386、`AsyncFd` の unsound、1.53.3 で修正) Cargo.lock の変更は tokio の版と checksum だけ
- rustls を 0.23.46、rustls-webpki を 0.103.16 に上げる (RUSTSEC-2026-0346 / 0347 / 0348 / 0349、RUSTSEC-2026-0382) Cargo.lock の変更は 2 package の版と checksum だけ `deny.toml` から rustls 系の ignore 5 件 (RUSTSEC-2025-0134 / RUSTSEC-2026-0049 / 0098 / 0099 / 0104) を外す

### Changed
- **破壊的:** `SignalBridge::new` / `add_source` / `update` / `tick` は `Result<_, SignalError>` を返す `min > max`、有限でない範囲、幅があふれる範囲、`NaN` か負の speed limit、有限でないか負の weight、有限でない強度と時刻を断る 負の weight は以前 0 に丸めていた
- CI: `fuzz.yml` の `Run fuzz target` の `continue-on-error` を外し、crash で job を red にする artifact は残す
- Licence: `AGPL-3.0-or-later` → `LicenseRef-Proprietary`
- CI: `ci.yml` と `security-audit.yml` を `ci/**` の branch でも走らせ (main に入れる前に同じ検査を通す)、`ci.yml` は手動実行もでき、main 以外の古い run は打ち切る

### Added
- `rust-version = "1.88"` (reqwest → icu 2.3 の要求、`cargo +1.88 check` green / 1.87 は deps で拒否)
- `ci.yml`: fmt + actionlint のみ → test (default + no-default) / clippy `--all-targets` pedantic `-D warnings` 2 variant / `msrv` 1.88 / `feature-powerset` (depth 2) / doc `-D warnings`、rust-cache

### Fixed
- `SignalBridge`: `add_source` が smoothing window の分を先に確保していたので、大きい window で panic か abort していた 確保は値が入る時に行う
- `SignalBridge`: weight の合計があふれると融合値が 0 になり最小位置へ動いていた 合計があふれた時は最大の weight を基準に取り直し、加重平均を返す
- clippy pedantic 3 件 (test の `assert!(a == b)` → `assert_eq!`)

## [0.1.0] - 2026-03-05

### Added
- Protocol trait with 5 adapters: Buttplug.io, MQTT, REST, OSC, WebSocket
- Device abstraction: ActuatorType, Device, DeviceManager, DeviceMapping
- Safety layer: IntensityLimiter (hard cap + soft compression), per-type limits
- EmergencyStop: lock-free, broadcast-based global panic button
- GradualRamp: configurable curve (linear, ease-in, ease-out, ease-in-out)
- SignalBridge: multi-source weighted fusion, smoothing, speed limiting
- MultiMapper: per-device scaling, inversion, delay, source filtering
- Integration tests covering full pipeline
