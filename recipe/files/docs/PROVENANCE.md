# Provenance — HAProxy (`3.4.6-CE-ubuntu24.04-r11`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://git.haproxy.org/git/haproxy-3.4.git
- Revision built: `v3.4.6` (commit `56332c50b5291cfbbfd440d958adc988fbf87e2f`)
- Source tree: `98cbc2f2c71839bc24fb4454799e109179f1a5360386051ccc40b4b2b88c6216` over 1497 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: the source was checked for enterprise code before the build (CE audit at acquire). Unused third-party device-detection add-ons are removed from the source before the build: addons/51degrees, addons/deviceatlas, addons/wurfl.

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796332954` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/haproxy:3.4.6-CE-ubuntu24.04-r11` — index digest `sha256:3c70aedb46bbfc45a735af50f56570998fb8d72d0099d242111dee3d397f3e72` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:5214421701db17571d9b7dd93fb913f83d9e424b2b744c102aa44b0f7ffed572` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/haproxy:3.4.6-CE-ubuntu24.04-r11`

## Pinned inputs, and why

- 27 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 7, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-haproxy-3.4.6-CE-ubuntu24.04-r11.trail.json`, published beside this archive and signed with the release key (`ReadyStack-haproxy-3.4.6-CE-ubuntu24.04-r11.trail.json.sigstore`), and readable at https://readystack.dev/products/haproxy/trail/3.4.6-CE-ubuntu24.04-r11.

