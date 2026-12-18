<p align="center"><img src="docs/assets/cathedral-mark.png" alt="Cathedral" width="112"></p>
<h1 align="center">Mining Cathedral (SN94)</h1>
<p align="center"><em>Operator guide for verified compute mining on Bittensor Subnet 94</em></p>

Start at the [repository overview](README.md) for the ecosystem map and hardware
summary. If you are bringing a bare-metal AMD SEV-SNP server, start with
[Bring your compute](docs/BRING_YOUR_COMPUTE.md).

## Contents

1. [How mining works](#how-mining-works)
2. [Current hardware support](#current-hardware-support)
3. [What you need](#what-you-need)
4. [Public GHCR miner images](#public-ghcr-miner-images)
5. [AMD SEV-SNP path](#amd-sev-snp-path)
6. [Intel TDX path](#intel-tdx-path)
7. [Register and confirm on chain](#register-and-confirm-on-chain)
8. [Multi-machine fleets](#multi-machine-fleets)
9. [Stop and get help](#stop-and-get-help)

## How mining works

Cathedral's [SN94 validator](https://github.com/cathedralai/cathedral-validator)
verifies serving miners directly. It does not download weights from Cathedral
and does not use a weight relay.

In each scoring cycle, for every serving UID, the validator:

1. reads the miner's on-chain HTTPS endpoint (`IPv4:8081`);
2. sends a signed challenge with a fresh nonce over HTTPS;
3. verifies fresh confidential-computing evidence bound to the miner hotkey,
   nonce, and the worker's live TLS public key (SPKI);
4. reads the miner's fleet manifest (if running multiple machines on one UID)
   through the verified channel and verifies each secondary machine;
5. **zeroes every claimant involved in a duplicate endpoint, hardware identity
   (`CHIP_ID`), or TLS key**;
6. sends one bounded SAT task to each surviving machine and checks the returned
   answer; and
7. writes SN94 weights directly to chain, assigning the compute lane (~10%) to
   distinct verified machines belonging to owner-approved hotkeys and burning
   unearned shares.

Registration, uptime, a quote, or a self-reported machine count earns nothing
by itself. Verification alone also earns nothing unless the hotkey is on the
approved list ([Gated compute](https://github.com/cathedralai/cathedral-validator/blob/main/docs/GATED_COMPUTE.md)).
Weight does not guarantee TAO: the subnet must have positive emission.

## Current hardware support

| Hardware path | Current status | Admission & scoring boundary |
|---|---|---|
| **AMD SEV-SNP (bare metal)** | Open for founding miner applications | Requires EPYC 9004 Genoa family, single socket, native `/dev/sev-guest`, validator measurement & TCB policy admission, approved hotkey, and passing SAT |
| **Intel TDX confidential VM** | Supported in validator source | Requires native `/sys/kernel/config/tsm/report`, approved hotkey, fresh TDX quote, and passing SAT |
| **Multiple machines on one UID** | Supported (up to 31 secondary origins) | Each physical machine must independently pass verification; duplicate `CHIP_ID`, endpoint, or TLS key scores zero |
| **GPU** | Not qualified | Not an active SN94 compute mining path |

A hardware attestation quote proves the hardware identity, firmware TCB, guest
launch measurement, and binding to the live TLS key at boot. It does not
remotely attest the OCI image digest or continuous runtime integrity after boot.

## What you need

- **Hardware:** An AMD SEV-SNP bare-metal server exposing native
  `/dev/sev-guest` inside the confidential guest (recommended path; see
  [Bring your compute](docs/BRING_YOUR_COMPUTE.md)), or an Intel TDX
  confidential VM with `/sys/kernel/config/tsm/report`. Plain AMD SEV and
  vTPM attestation are not accepted.
- **Guest software:** Linux/amd64, Docker, `curl`, and a process supervisor
  (`systemd`) inside the confidential guest.
- **Networking:** Public IPv4 address with inbound TCP port `8081` open.
- **Validator-access control host:** A separate miner-owned host that signs and
  refreshes the short-lived list of current SN94 validator-permit hotkeys so
  your worker answers only valid SN94 validators.
- **Wallet machine (separate):** Bittensor CLI (`btcli` 11.1.0+) and your
  SN94 wallet.

> [!CAUTION]
> **Keep your coldkey and wallet off every worker.** Workers need only your
> public hotkey SS58 address. Each worker generates its own TLS private key
> inside confidential memory, and your validator-access signing seed stays on
> your separate control host.

## Public GHCR miner images

Cathedral publishes immutable, digest-pinned miner container images on GitHub
Container Registry (GHCR).

> [!NOTE]
> Published GHCR image names retain the legacy `sn39` package prefix for
> continuity. Every production image is explicitly labeled
> `org.cathedral.image-chain=finney-94` and refuses to run on any other chain.

Always pull by immutable `sha256` digest and verify the platform, chain label,
and runtime contract label before starting a worker:

### AMD SEV-SNP miner image

```bash
SNP_IMAGE='ghcr.io/cathedralai/cathedral-sn39-snp-miner@sha256:3e1cb9144417e1e0d526445a43245e305e772cae0568202a332183071ef0c584'

docker pull --platform linux/amd64 "$SNP_IMAGE"

test "$(docker image inspect "$SNP_IMAGE" --format '{{.Os}}/{{.Architecture}}')" = linux/amd64
test "$(docker image inspect "$SNP_IMAGE" --format '{{index .Config.Labels "org.cathedral.image-chain"}}')" = finney-94
test "$(docker image inspect "$SNP_IMAGE" --format '{{index .Config.Labels "org.cathedral.sn94.runtime-contract"}}')" = snp-signed-validator-fleet-v1
```

### Intel TDX audit miner image

```bash
TDX_IMAGE='ghcr.io/cathedralai/cathedral-sn39-audit-miner@sha256:7f32aaa75cf2feecde572ff8c9d9985bb9601871b99d68a25a9148bbc3746b4b'

docker pull --platform linux/amd64 "$TDX_IMAGE"

test "$(docker image inspect "$TDX_IMAGE" --format '{{.Os}}/{{.Architecture}}')" = linux/amd64
test "$(docker image inspect "$TDX_IMAGE" --format '{{index .Config.Labels "org.cathedral.image-chain"}}')" = finney-94
test "$(docker image inspect "$TDX_IMAGE" --format '{{index .Config.Labels "org.cathedral.sn94.runtime-contract"}}')" = signed-validator-fleet-v1
```

Inspecting and pulling an image proves only local image metadata in Docker. It
does not prove hardware attestation, validator admission, weight, or emission.

## AMD SEV-SNP path

1. **Check your bare-metal host** using [`scripts/snp_host_check.py`](scripts/snp_host_check.py)
   as documented in [Bring your compute](docs/BRING_YOUR_COMPUTE.md#1-check-your-server).
   Verify:
   - AMD EPYC 9004 (Genoa family), 1 populated socket (`SINGLE_SOCKET` policy).
   - BIOS: SMEE, SEV-SNP, IOMMU enabled; SEV-ES ASID space > 0.
   - Firmware TCB at or above Genoa floor (`boot_loader >= 12`, `tee >= 0`,
     `snp >= 28`, `microcode >= 88`; `snp >= 30` recommended).
   - `CHIP_ID` unmasked and VCEK-signed (report versions 3, 4, or 5).
2. **Apply as a founding miner** via
   <https://cathedral.computer/bring-your-compute/> with the JSON summary from
   `snp_host_check.py`.
3. **Complete hardware review & admission:** Approved operators receive the
   onboarding bundle and guest launch measurement parameters. Remember:
   - Run **one scored SNP guest per physical host**. Two guests on one host
     share a `CHIP_ID` and both score zero.
   - Guest policy must run at VMPL 0 with debug and migration agent disabled.
   - After any BIOS or SEV firmware update, commit the new TCB and relaunch the
     guest.
4. **Pull and verify the pinned SNP image** above, configure signed validator
   access and `/etc/cathedral/validator-access/fleet.json`, and start the worker
   under `systemd`.
5. **Verify HTTPS reachability before registering:** The SNP worker requires
   signed validator requests. An unsigned `POST /v1/evidence` must return
   HTTP `401` with `{"error":"unauthorized"}`:

```bash
HEALTH_BODY="$(mktemp)"
HEALTH_STATUS="$(curl --insecure --silent --show-error \
  --connect-timeout 5 \
  --output "$HEALTH_BODY" \
  --write-out '%{http_code}' \
  --header 'Content-Type: application/json' \
  --data '{}' \
  https://YOUR_PUBLIC_IPV4:8081/v1/evidence)"
test "$HEALTH_STATUS" = 401
grep -Fx '{"error":"unauthorized"}' "$HEALTH_BODY"
rm -f "$HEALTH_BODY"
```

This proves only that the HTTPS worker responds and enforces validator
signatures. It does not prove AMD evidence, admission, SAT, weight, or emission.

## Intel TDX path

For approved operators running an Intel TDX confidential VM:

1. Confirm native TDX quote access inside the guest:
   ```bash
   sudo test -r /sys/kernel/config/tsm/report -a -w /sys/kernel/config/tsm/report
   ```
2. Pull and verify the pinned `cathedral-sn39-audit-miner` digest listed above.
3. Configure recurring signed validator-access snapshot refresh from your
   control host and place `/etc/cathedral/validator-access/fleet.json` on the
   worker (`owner root:root`, mode `0644`):
   ```json
   {
     "schema": "cathedral_worker_fleet_v1",
     "worker_hotkey": "YOUR_PUBLIC_HOTKEY",
     "endpoints": []
   }
   ```
4. Verify HTTPS reachability before registering. For the current TDX migration
   bridge image, an empty `POST /v1/evidence` returns HTTP `400` with
   `{"error":"invalid evidence schema"}`:

```bash
HEALTH_BODY="$(mktemp)"
HEALTH_STATUS="$(curl --insecure --silent --show-error \
  --connect-timeout 5 \
  --output "$HEALTH_BODY" \
  --write-out '%{http_code}' \
  --header 'Content-Type: application/json' \
  --data '{}' \
  https://YOUR_PUBLIC_IPV4:8081/v1/evidence)"
test "$HEALTH_STATUS" = 400
grep -Fx '{"error":"invalid evidence schema"}' "$HEALTH_BODY"
rm -f "$HEALTH_BODY"
```

## Register and confirm on chain

Only after your hotkey is approved and your worker stays running and passes the
reachability check, register and announce the axon from your **separate wallet
machine**:

```bash
btcli --network finney \
  --wallet YOUR_WALLET \
  --wallet-hotkey YOUR_HOTKEY \
  subnet register --netuid 94

btcli --network finney \
  --wallet YOUR_WALLET \
  --wallet-hotkey YOUR_HOTKEY \
  axon set --netuid 94 --ip YOUR_PUBLIC_IPV4 --port 8081
```

Confirm your assigned UID and validator weight rows (read-only):

```bash
btcli --network finney query uid \
  --netuid 94 --hotkey YOUR_PUBLIC_HOTKEY

btcli --network finney --json query weights --netuid 94
```

You can also inspect finalized public results at
<https://cathedral.computer/leaderboard/>.

A healthy worker is not proof of weight, and weight is not proof of TAO
emission.

## Multi-machine fleets

One approved hotkey UID can serve multiple physical hosts (up to 31 secondary
origins):

- Run one confidential guest per physical host, each with its own public IPv4,
  port `8081`, in-guest TLS key, and fresh validator-access snapshot signed by
  your single control-host signing key.
- Keep the on-chain axon pointed at your primary machine. Do not register a
  second hotkey or axon for secondary machines.
- List secondary origins in the primary worker's
  `/etc/cathedral/validator-access/fleet.json` (installed atomically as
  `root:root`, mode `0644`):

```json
{
  "schema": "cathedral_worker_fleet_v1",
  "worker_hotkey": "YOUR_PUBLIC_HOTKEY",
  "endpoints": [
    "https://SECOND_MACHINE_PUBLIC_IPV4:8081"
  ]
}
```

Reusing an endpoint, hardware identity (`CHIP_ID`), or TLS key across any
machines in a cycle causes every colliding claimant to score zero.

## Stop and get help

Stop before registering if a digest check, `snp_host_check.py` result, TEE
device check, or HTTPS reachability check fails.

- **General mining issues:** Open an issue in
  [cathedral-miner/issues](https://github.com/cathedralai/cathedral-miner/issues)
  with the image digest, CPU/TEE model, failing step, and redacted output.
- **Security vulnerabilities:** Report privately through the
  [Security policy](SECURITY.md).
- **Never post** coldkeys, seed phrases, wallet files, snapshot signing seeds,
  TLS private keys, bearer tokens, raw attestation reports, or unredacted
  environment files.

License: [MIT](LICENSE).
