# Bring your compute to Cathedral

For Bittensor SN94 miners with an AMD SEV-SNP bare-metal server. You keep root
and the hardware; the AMD chip proves what runs inside the confidential guests,
so Cathedral does not have to trust your host.

The rule is simple: **no valid chip-signed report, no workloads and no weight.**
A server earns compute weight only while its SN94 miner guest verifies at the
validator and its hotkey is on the approved list in the signed validator
release.

## Current status

- **Applications:** Open. Founding miners are reviewed by hand.
- **Admitted CPU generation:** AMD EPYC 9004 (Genoa family, including Bergamo
  97x4 and Siena 8004). EPYC 7003 (Milan) and EPYC 9005 (Turin) can apply, but
  are not admitted by the validator policy yet.
- **Payout today:** SN94 validator weight from the compute lane (~10% of the
  weight vector), split by distinct verified machines on approved hotkeys.
- **Rollout:** Admitted machines take test traffic first before any customer
  workloads are enabled. Dedicated customer workloads remain on Cathedral's
  leased hosts.

## 1. Check your server

Run the read-only host check on your bare-metal server as `root` before
applying. It reads `/proc`, `/sys`, cgroup misc capacity, and AMD
`SNP_PLATFORM_STATUS` on `/dev/sev`. It writes no files, opens no network
connections, and prints no keys or serial numbers.

Verify the SHA-256 digest and read the script before running it:

```bash
curl -fsSLO https://raw.githubusercontent.com/cathedralai/cathedral-miner/main/scripts/snp_host_check.py
echo "c4b591f7608fd7d83c0cb4c97b05db1f0645bf16fb31c328e2321c2a8307f284  snp_host_check.py" | sha256sum -c
less snp_host_check.py
sudo python3 snp_host_check.py
```

Also check <https://cathedral.computer/bring-your-compute/> and
<https://cathedral.computer/miners.md> for the latest operator notices. Do not
run any copy whose digest does not match.

Each line prints `PASS`, `WARN`, `FAIL`, `UNKNOWN`, or `INFO`, followed by a
JSON summary. Exit `0` means ready, `1` means at least one `FAIL` to fix, and
`2` means something could not be read. A passing check is not admission; step 4
is.

### Hardware & firmware checklist

| Requirement | Specification | Notes |
|---|---|---|
| **CPU** | AMD EPYC 9004 Genoa family (Genoa 9xx4, Bergamo 97x4, Siena 8004) | Milan (7003) and Turin (9005) report `WARN` and can apply, but are not admitted yet |
| **Sockets** | Exactly 1 populated CPU socket | Validators require the guest `SINGLE_SOCKET` bit by default; upstream Linux KVM cannot set it on 2-socket hosts |
| **BIOS** | SMEE, SEV-SNP, SNP memory coverage, IOMMU enabled; SEV-ES ASID space > 0 | Plain SEV and vTPM are not accepted |
| **Firmware (TCB)** | Genoa floor: boot loader >= 12, TEE >= 0, SNP >= 28, microcode >= 88 | SNP 28–29 reports `WARN`: planned floor is SNP 30 (update SEV firmware early) |
| **CHIP_ID** | Unmasked, real VCEK-signed hardware identity | Masked or all-zero chip IDs and VLEK-signed reports are rejected |
| **Host OS** | Bare-metal Linux with `root`, `kvm_amd sev_snp=Y`, `/dev/sev` | Not a cloud VM or nested hypervisor |
| **Memory** | 128 GB minimum, 384 GB+ ideal | Usable `MemTotal` must be >= 120 GiB |
| **Storage** | ~1 TB local NVMe recommended | Used for local workload scratch |
| **Network** | Public IPv4 with inbound TCP `8081` | Needed for signed validator HTTPS challenges |

The host check can read only current and reported TCB. Committed and launch TCB
appear inside the guest's signed attestation report and are verified at
admission.

**Not admissible:** Ryzen, EPYC 4004, Intel CPUs, and cloud confidential VMs
(Azure vTPM, AWS VLEK, or shared hosts that collide on `CHIP_ID`).

## 2. Apply

Submit the founding miner application linked from
<https://cathedral.computer/bring-your-compute/> (also listed at
<https://cathedral.computer/miners.md>) and paste the JSON summary from step 1.

Cathedral reviews each application by hand and replies with onboarding
parameters and the approved-hotkey schedule if accepted. Do not pay to register
or announce an axon before your hardware and hotkey are reviewed.

## 3. Prepare your confidential guest & verify firmware

Once accepted, Cathedral provides the onboarding instructions and signed
configuration for your approved hotkey:

- **One scored SEV-SNP guest per physical host.** Every guest on a physical
  machine reports the same `CHIP_ID`, and SN94 validators score every claimant
  that shares a hardware identity as **zero**.
- **Keys stay inside SNP memory.** The miner guest generates its own TLS private
  key inside confidential memory; your host never holds it, and your Bittensor
  coldkey and wallet never touch the server.
- **Commit firmware updates.** After any BIOS or SEV firmware upgrade, commit
  the new TCB (for example via `snphost commit` or your BIOS vendor tool) and
  relaunch the guest. Validators enforce the TCB floor component-by-component
  across current, reported, committed, and launch TCB.

See [MINING.md](../MINING.md) for the pinned public GHCR miner images,
validator-access requirements, and chain registration commands.

## 4. Admission & continuous verification

After onboarding and approval:

1. Your hotkey is added to the approved compute-miner list in the signed
   [cathedral-validator](https://github.com/cathedralai/cathedral-validator)
   release (`docs/GATED_COMPUTE.md`).
2. Validators read your on-chain HTTPS endpoint, send a signed fresh nonce
   challenge, verify the AMD certificate chain against pinned roots, confirm the
   guest measurement, TCB floor, `SINGLE_SOCKET` policy, and unique `CHIP_ID`,
   and verify a bounded SAT task.
3. Newly admitted compute nodes pass through test traffic and probation before
   taking general workloads.
4. Any reboot, failed attestation check, expired validator-access snapshot, or
   duplicate hardware identity drops the machine out of scoring until it passes
   fresh verification again.

## 5. How you are paid

- The compute lane receives approximately **10% of the SN94 weight vector**;
  the Escape Room lane receives up to **10%** for proven breaks, and the rest is
  burned to the subnet owner hotkey. See
  [Gated compute](https://github.com/cathedralai/cathedral-validator/blob/main/docs/GATED_COMPUTE.md)
  in `cathedral-validator` for the exact weight-splitting rules.
- Today, the compute lane is split across distinct verified machines belonging
  to approved hotkeys — so a verified 128 GB host and a verified 1 TB host earn
  the same compute unit until delivery-anchored weighting is enabled.
- Weight does not guarantee TAO: actual rewards depend on subnet emission and
  consensus across SN94 validators.

## What is honest to tell your customers and yourself

- **What SEV-SNP proves:** AMD hardware protects guest memory and the keys
  created inside it from the host OS and proves the initial guest launch
  measurement and firmware TCB.
- **What SEV-SNP does not hide:** You retain physical power, network, and BMC
  control — you can stop the server at any time, and upstream networks observe
  traffic metadata.
- **What does not earn weight:** Passing `snp_host_check.py`, registering on
  SN94, maintaining uptime, or returning an attestation report alone earns
  nothing without hotkey approval and passing validator rounds.

## Leaving the network

Stop the guest or power off the server. Validators drop an unreachable or
unverifying machine automatically on the next cycle. Notify Cathedral if you
leave permanently so your hotkey can be removed from the approved list at the
next signed validator release.
