<p align="center"><img src="docs/assets/cathedral-mark.png" alt="Cathedral" width="112"></p>
<h1 align="center">Cathedral Miner</h1>
<p align="center"><em>Hardware-attested AMD SEV-SNP compute mining for Bittensor Subnet 94</em></p>
<p align="center">
  <a href="docs/BRING_YOUR_COMPUTE.md"><strong>Bring your compute</strong></a>&ensp;·&ensp;<a href="MINING.md">Mining guide</a>&ensp;·&ensp;<a href="#public-ghcr-images">Miner images</a>&ensp;·&ensp;<a href="#the-cathedral-ecosystem">Ecosystem</a>
</p>
<p align="center"><sub>Bittensor SN94&ensp;·&ensp;AMD SEV-SNP&ensp;·&ensp;Hardware-Verified Compute</sub></p>
<p align="center"><sub><a href="https://cathedral.computer">cathedral.computer</a>&ensp;·&ensp;<a href="https://x.com/cathedralhq">X (@cathedralhq)</a></sub></p>

> [!IMPORTANT]
> **Bring your AMD SEV-SNP compute:** Compute mining is open to bare-metal AMD
> EPYC SEV-SNP servers. Check your machine with
> [`scripts/snp_host_check.py`](scripts/snp_host_check.py) and apply via
> [Bring your compute](docs/BRING_YOUR_COMPUTE.md). Only approved hotkeys earn
> compute weight, and only while their chip-signed attestation verifies.
>
> **Earn today with no hardware:** The
> [Cathedral Escape Room](https://github.com/cathedralai/cathedral-escape) is
> open to any hotkey registered on SN94 — break out of a sealed sandbox, prove
> it, and earn from the escape lane.

<br>

<p align="center">
  <img src="docs/assets/sn94-miner-flow.png" alt="Verified AMD SEV-SNP hardware earns SN94 compute weight: five-step flow across Operator / Miner, SN94 Validator, and Bittensor SN94." width="960">
</p>

<br>

Cathedral turns independently operated bare-metal servers into a verifiable
confidential-compute network on Bittensor Subnet 94 (SN94). Miners supply
AMD SEV-SNP hardware; validators directly verify chip-signed hardware evidence
and bounded live work, deduplicate machines by hardware identity, and write
weights to chain with no weight relay.

## The Cathedral ecosystem

| Repository / Surface | What it is | Start here when |
|---|---|---|
| **cathedral-miner** *(this repo)* | SN94 compute mining, hardware readiness checks, and onboarding | You want to mine on SN94 with AMD SEV-SNP bare metal |
| [cathedral-escape](https://github.com/cathedralai/cathedral-escape) | Break out of a sealed sandbox, prove it, and earn on SN94 | You want to mine on SN94 today with skill and no hardware |
| [cathedral-validator](https://github.com/cathedralai/cathedral-validator) | SN94 validator, signed automatic updates, and direct weight setting | You want to run a validator or inspect how weights are calculated |
| [cathedral-cli](https://github.com/cathedralai/cathedral-cli) | Command-line tools for Cathedral workflows | You want a unified CLI interface for Cathedral roles |
| [cathedral.computer](https://cathedral.computer) | Verified confidential compute platform, receipts, and leaderboard | You want to run confidential workloads, check live receipts, or apply |

> [!NOTE]
> The commercial sandbox engine (`cathedral-sandbox`) is maintained privately.
> All chip-signed AMD SEV-SNP hardware attestations, Escape Room receipts,
> validator weight rules, and published miner container digests remain publicly
> verifiable.

## How mining works

1. **Apply and serve:** Operators verify bare-metal AMD SEV-SNP readiness,
   apply for founding-miner hotkey approval, and run the pinned miner guest
   over HTTPS on TCP port `8081`.
2. **Signed validator challenge:** Each SN94 validator reads the miner's
   on-chain axon and sends a signed request carrying a fresh nonce.
3. **Chip-signed proof and live work:** Inside confidential memory, the AMD
   chip signs an attestation report binding the nonce, miner hotkey, and live
   TLS key, and the worker returns a bounded SAT task result.
4. **Verify, deduplicate, and gate:** The validator checks the AMD certificate
   chain against pinned roots, verifies the guest measurement and firmware TCB
   floor, rejects any duplicate `CHIP_ID`, endpoint, or TLS key (all colliding
   claimants score zero), and checks the approved-hotkey list.
5. **Direct on-chain weights:** Validators commit and reveal weights directly
   to Bittensor SN94:
   - **~10%** to the **compute lane** (split across distinct verified machines
     on approved hotkeys).
   - **~10%** to the **Escape Room lane** (split across proven breaks in the
     active window).
   - **80%+ burned** to the subnet owner hotkey (including any unearned share).

Registration, uptime, an attestation report, or a self-reported machine count
earns nothing on its own. See
[Gated compute](https://github.com/cathedralai/cathedral-validator/blob/main/docs/GATED_COMPUTE.md)
in `cathedral-validator` for the full scoring specification.

## Hardware requirements (AMD SEV-SNP)

| Requirement | Specification |
|---|---|
| **CPU** | AMD EPYC 9004 Genoa family (Genoa 9xx4, Bergamo 97x4, Siena 8004). Milan (7003) and Turin (9005) can apply, not admitted yet. |
| **Sockets** | **1 populated CPU socket** (validators require the guest `SINGLE_SOCKET` bit by default). |
| **BIOS & firmware** | SMEE, SEV-SNP, IOMMU enabled; SEV-ES ASID space > 0; Genoa TCB floor boot loader >= 12, TEE >= 0, SNP >= 28 (`>= 30` recommended), microcode >= 88; `CHIP_ID` unmasked. |
| **Host** | Bare-metal Linux with `root`, `kvm_amd sev_snp=Y`, `/dev/sev` (native `/dev/sev-guest` inside the guest). Not a cloud VM. |
| **Memory & disk** | 128 GB RAM minimum (384 GB+ ideal); ~1 TB local NVMe recommended. |
| **Network** | Public IPv4 with inbound TCP `8081`. |

Not admissible for bare-metal compute onboarding: Ryzen, EPYC 4004, Intel CPUs,
and cloud confidential VMs (Azure vTPM, AWS VLEK, or shared hosts).

## Quick start / Apply

### 1. Check your bare-metal host

Download [`scripts/snp_host_check.py`](scripts/snp_host_check.py), verify its
SHA-256 checksum, inspect it, and run it as `root` on your bare-metal server.
It is strictly read-only — no writes, no network traffic, no keys.

```bash
curl -fsSLO https://raw.githubusercontent.com/cathedralai/cathedral-miner/main/scripts/snp_host_check.py
echo "c4b591f7608fd7d83c0cb4c97b05db1f0645bf16fb31c328e2321c2a8307f284  snp_host_check.py" | sha256sum -c
less snp_host_check.py
sudo python3 snp_host_check.py
```

### 2. Submit your founding miner application

Paste the JSON summary printed by `snp_host_check.py` into the application form
at <https://cathedral.computer/bring-your-compute/> (also linked from
<https://cathedral.computer/miners.md>).

### 3. Onboard and launch

Follow [Bring your compute](docs/BRING_YOUR_COMPUTE.md) and the full
[Mining guide](MINING.md) in order. Do not pay to register a hotkey on SN94
until your hardware and hotkey have been reviewed and approved.

## Public GHCR images

Cathedral publishes immutable, digest-pinned miner images on GHCR. Always pull
by `sha256` digest and verify the `org.cathedral.image-chain=finney-94` and
runtime contract labels before launching:

| Path | Published immutable image | Runtime contract label |
|---|---|---|
| **AMD SEV-SNP** | `ghcr.io/cathedralai/cathedral-sn39-snp-miner@sha256:3e1cb9144417e1e0d526445a43245e305e772cae0568202a332183071ef0c584` | `snp-signed-validator-fleet-v1` |
| **Intel TDX** | `ghcr.io/cathedralai/cathedral-sn39-audit-miner@sha256:7f32aaa75cf2feecde572ff8c9d9985bb9601871b99d68a25a9148bbc3746b4b` | `signed-validator-fleet-v1` |

*Note: Image names keep the legacy `sn39` package prefix, while every production
image carries `org.cathedral.image-chain=finney-94` and refuses any other
subnet.* See [MINING.md](MINING.md#public-ghcr-miner-images) for exact pull
and label-verification commands.

## Verification & security

- **Wallet isolation:** Never copy a Bittensor coldkey, mnemonic, or wallet
  file onto a miner host. Workers use only your public hotkey SS58 address and
  generate their TLS private key inside confidential memory.
- **One scored guest per host:** Every guest on a physical host reports the
  same `CHIP_ID`; validators zero every claimant in a hardware collision.
- **Honest boundaries:** AMD SEV-SNP protects guest memory and in-guest keys
  from the host OS and binds the initial launch measurement and firmware TCB.
  It does not hide network traffic metadata or remotely attest runtime state
  changes after boot.
- **Responsible disclosure:** Report vulnerabilities privately through the
  **Security** tab of this repository — see [SECURITY.md](SECURITY.md).

## Support

- **Operator docs:** [Bring your compute](docs/BRING_YOUR_COMPUTE.md) ·
  [Mining guide](MINING.md) ·
  [cathedral.computer/miners.md](https://cathedral.computer/miners.md)
- **Live board:** [cathedral.computer/leaderboard](https://cathedral.computer/leaderboard/)
- **Issues:** Open an issue in
  [cathedral-miner/issues](https://github.com/cathedralai/cathedral-miner/issues)
  with your image digest, CPU/TEE model, failing step, and redacted logs. Never
  post private keys, wallets, signing seeds, tokens, or raw attestation reports.

<br>
<p align="center"><sub>Cathedral&ensp;·&ensp;<a href="https://cathedral.computer">cathedral.computer</a>&ensp;·&ensp;Bittensor SN94&ensp;·&ensp;<a href="LICENSE">MIT License</a></sub></p>
