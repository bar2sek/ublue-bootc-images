# ublue-bootc-images

Declarative **Golden Image Factory** building signed, immutable [`bootc`](https://containers.github.io/bootc/) Linux OS images on top of [Universal Blue](https://universal-blue.org/) via GitHub Actions and publishing them to GitHub Container Registry (GHCR).

## Fleet Images

| Image | Base | Target Role | Key Additions |
| :--- | :--- | :--- | :--- |
| `ghcr.io/bar2sek/ucore-server:stable` | `ghcr.io/ublue-os/ucore:stable-zfs` | 24/7 Docker/ZFS server & RTC-wake ZFS backup NAS | `amazon-ssm-agent`, `nut`, `sanoid`/`syncoid`, `restic`, `lazydocker`, `smartmontools` |
| `ghcr.io/bar2sek/bazzite-gaming:stable` | `ghcr.io/ublue-os/bazzite-nvidia-open:stable` | On-demand bare-metal NVIDIA gaming desktop | `sshd` enabled, `uhid` gamepad module for Sunshine/Moonlight |

## How Image-Based Patching Works

1. **Weekly Scheduled Rebuild (`.github/workflows/build.yml`):** GitHub Actions rebuilds each image on a weekly cron (and on pushes to `main`), pulling upstream Fedora kernel, OpenZFS, NVIDIA, and security updates.
2. **CVE Visibility:** Trivy scans each built image before deployment.
3. **Supply-Chain Signing:** Images are signed with Cosign using `COSIGN_PRIVATE_KEY` (stored as a GitHub Actions secret; public key published in `cosign.pub`).
4. **Atomic Rollouts & Rollbacks:** Hosts stage new layers into an inactive boot slot in the background and boot cleanly into the new image on reboot. If anything misbehaves, `bootc rollback` restores the previous OS image in seconds.

## Initial Cosign Setup (One-Time)

Generate a signing keypair locally (leave password empty for automated GitHub Actions signing):

```bash
COSIGN_PASSWORD="" cosign generate-key-pair
```

1. Store the contents of `cosign.key` in GitHub Repository Secrets as `COSIGN_PRIVATE_KEY`.
2. Delete the local `cosign.key` (or store it offline in your password manager) — it is gitignored and must never be committed.
3. Commit `cosign.pub` to the repository.

## Switching a Host to an Image

```bash
sudo bootc switch ghcr.io/bar2sek/ucore-server:stable
```

```bash
sudo bootc switch ghcr.io/bar2sek/bazzite-gaming:stable
```
