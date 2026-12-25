# The Mik Mak Muk Cluster

This repository provides the baseline Ansible automation for a 3-node HP EliteDesk/ProDesk Mini cluster (`mik`, `mak`, `muk`).

It manages a **pure hardware and OS base setup** on CachyOS—optimizing kernel parameters, GPU video acceleration, and
NVMe power states at the host layer before deploying container or orchestration workloads.

---

## Hardware Overview

| Hostname | Model | CPU | RAM | Primary Role |
| :--- | :--- | :--- | :--- | :--- |
| **mik** | HP EliteDesk 800 Mini G4 | Intel i5-8500 (65W) | 64 GB | Primary Master / Heavy Workloads |
| **mak** | HP ProDesk 600 Mini G4 | Intel i5-8500T (35W) | 32 GB | Worker Node |
| **muk** | HP ProDesk 400 Mini G4 | Intel i5-8500T (35W) | 16 GB | Worker Node / Ingress |

For physical mounting, storage layout, networking, and hardware design rationales, see the [Architecture Decision
Records (ADRs)](./adr/).

---

## Architecture Decision Records (ADRs)

Design choices and hardware constraints are tracked in the [`adr/`](./adr/) directory:

* [ADR 0001: Record Architecture Decisions](./adr/0001-record-architecture-decisions.md)
* [ADR 0002: Storage Layout & NVMe Boot Strategy](./adr/0002-storage-layout-and-nvme-only-boot.md)
* [ADR 0003: Under-Desk Sleeve Mounting](./adr/0003-physical-desk-sleeve-mounting.md)
* [ADR 0004: Ansible Framework Choice](./adr/0004-ansible-for-declarative-agentless-automation.md)
* [ADR 0005: Decoupling Base OS from Workloads](./adr/0005-separate-scope-for-base-os-and-workload-setup.md)
* [ADR 0006: Standalone Reboot Operations](./adr/0006-standalone-reboot-operations.md)
* [ADR 0007: CPU Undervolting & Microcode Lock Handling](./adr/0007-cpu-undervolting-strategy.md)
* [ADR 0008: Disabling CPU Security Mitigations](./adr/0008-disabling-cpu-security-mitigations.md)
* [ADR 0009: Requiring Password for Privilege Escalation](./adr/0009-requiring-password-for-privilege-escalation.md)
* [ADR 0010: Removing Intel Undervolting and Thermald from Project Configuration](./adr/0010-disabling-intel-undervolting-and-thermald.md)
* [ADR 0011: Selection of CachyOS as the Host Operating System](./adr/0011-Selection-of-CachyOS-as-the-host-operating-system.md)
* [ADR 0012: Manual Boostrapping with Ventoy](./adr/0012-Manual-bootstrapping-with-Ventoy.md)
* [ADR 0013: Renaming Hostnames to Mik, Mak, Muk](./adr/0013-Renaming-host-names-to-mik-mak-muk.md)
* [ADR 0014: Git Branching Strategy for Service Isolation](./adr/0014-git-branching-strategy.md)
* [ADR 0015: Storing ssh keys unencrypted](./0015-storying-ssh-keys-unencrytpted.md)
* [ADR 0016: Secret Scanning with Git Hooks](./adr/0016-secret-scanning-with-git-hooks.md)
* [ADR 0019: Internal speaker and monitor audio on mik](./adr/0019-all-audio-outputs-on-mik.md)
* [ADR 0020: Linters in the Hook and a Checks Workflow](./adr/0020-linters-in-the-hook-and-a-checks-workflow.md)

---

## Quickstart & Execution

### 1. Control Laptop Setup

Install dependencies on your Arch/CachyOS control laptop:

```bash
sudo pacman -Syu --noconfirm ansible-core ansible-lint git python-paramiko sshpass
ansible-galaxy collection install community.general community.crypto ansible.posix yamllint ansible-lint markdownlint-cli2 prettier editorconfig-checker 

```

### 2. Physical Node Bootstrap

1. Install minimal CachyOS via Ventoy USB on each host.
2. Set static DHCP reservations and optionally DNS A records on your router:

* **mik:** `192.168.105.2` (`mik.lab.local`)
* **mak:** `192.168.105.3` (`mak.lab.local`)
* **muk:** `192.168.105.4` (`muk.lab.local`)

1. Enable SSH daemon and configure local firewall access on each node:

```bash
sudo systemctl enable --now sshd
sudo ufw allow 22/tcp
sudo ufw reload

```

---

## Playbook Execution Sequence

Management is split between **Control Node Key Management**, **Managed Node Provisioning**, and **Routine Cluster Operations**.

### Privilege Escalation Rules (`-K` Option)

* **Use `-K` (`--ask-become-pass`)**: ONLY when executing playbooks against managed nodes using an interactive user
  account that requires a password for `sudo` (such as `bootstrap_user: kruse` during node setup/teardown).
* **DO NOT use `-K**`: When running tasks strictly on `localhost` (`controller-setup.yml` / `controller-teardown.yml`)
  or when operating via `ansible_management_user` (`myansibleuser`), which uses passwordless `sudo`.

---

### Teardown Sequence (Idempotency & Decommission Test)

Testing the full teardown sequence first verifies that all plays are fully idempotent and capable of cleaning up
existing configurations without throwing errors:

```bash
# Step 1: Revert base system configurations
# Uses myansibleuser (DO NOT use -K)
./teardown.yml

# Step 2: Remove management user account from target nodes
# REQUIRES -K to authenticate as bootstrap_user with sudo password
./ansible-user-teardown.yml -K

# Step 3: Delete local controller SSH keypair
# Runs on localhost only (DO NOT use -K)
./controller-teardown.yml

```

---

### Setup Sequence (Fresh Cluster Provisioning)

Execute these steps in order to provision control keys, bootstrap management users on all nodes, and apply base OS tuning:

```bash
# Step 1: Create dedicated SSH keypair on control node
# Runs on localhost only (DO NOT use -K)
./controller-setup.yml

# Step 2: Bootstrap management user on nodes using your personal account
# REQUIRES -K to enter your bootstrap_user sudo password
./ansible-user-setup.yml -K

# Step 3: Apply base OS setup & hardware tuning
# Uses myansibleuser (DO NOT use -K)
./setup.yml

```

---

### Routine Maintenance

Once the management user is provisioned, standard maintenance runs passwordlessly via `myansibleuser`.

```bash
# Cluster rolling reboot (reboots one node at a time)
./reboot.yml

# Reboot a single specific node
ansible-playbook reboot.yml --limit muk

```

### Benchmarks

`setup.yml` only configures the nodes; all measurement is done by `benchmark.yml`. Every benchmark writes one JSON
file per node to `/tmp/mikmakmuk-benchmarks/<benchmark>/<host>.json` on the control laptop (override the location with
`MIKMAKMUK_BENCHMARK_DIR`), and the run ends with a Markdown report in that same directory.

```bash
# Hardware audit, network, SSD, CPU, iGPU and combined-load benchmarks + Markdown report
./benchmark.yml

# Single benchmark (playbooks/benchmark-{hardware,network,ssd,cpu,igpu,full-load}.yml)
ansible-playbook playbooks/benchmark-cpu.yml --limit mak

# Rebuild the Markdown report / publish the results as cards in index.html
ansible-playbook playbooks/benchmark-report.yml
ansible-playbook playbooks/benchmark-update-index.yml

```

---

## Architecture Rationale: Dedicated Automation Lifecycle

Minimal base OS installs lack a standardized identity for background automation. Operating directly through personal
user accounts for cluster tasks introduces security and reliability risks:

* **Access Decoupling:** Personal SSH keys should never double as service credentials. Provisioning a dedicated keypair
  for `myansibleuser` isolates interactive admin access from continuous integration and automation.
* **Scoped Escalation:** Interactive accounts remain protected by mandatory password checks for `sudo`. Giving
  `myansibleuser` explicit `NOPASSWD` rights enables non-interactive, unattended playbooks to complete without breaking
  system security for human operators.
* **Ephemeral Footprint:** Decoupling setup into distinct key-creation (`controller-setup.yml`), node-bootstrap
  (`ansible-user-setup.yml`), and teardown playbooks allows management credentials to be provisioned on demand and
  purged completely whenever a node is decommissioned.

---

## Applied Base OS Configurations

* **SSH Key Deployment:** Provisions controller public keys into `authorized_keys` for `ansible_management_user` on
  target hosts ([OpenSSH Specification](https://www.openssh.com/manual.html)).
* **Package & Keyring Maintenance:** Updates Arch and CachyOS keyrings, syncs system packages (`pacman -Syu`), and
  installs hardware drivers (`intel-media-driver`, `libva-intel-driver`, `mesa`) ([Arch Wiki:
  VA-API](https://wiki.archlinux.org/title/Hardware_video_acceleration)).
* **Firewall Baseline:** Ensures standard UFW rules allow SSH access (`22/tcp`) on active interfaces ([Uncomplicated
  Firewall / Canonical](https://launchpad.net/ufw)).
* **Kernel Parameters (`/etc/cmdline.d/homelab-tuning.conf`):**
* `mitigations=off`: Disables CPU speculative execution side-channel mitigations for maximum Coffee Lake performance
  ([Linux Kernel Documentation: Spectre/Meltdown
  Mitigations](https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/spectre.html)).
* `i915.enable_guc=3`: Enables GuC (Graphics Microcontroller) and HuC (HEVC/H265 microcontroller) firmware for hardware
  video decoding and offloaded GPU scheduling ([Linux Kernel i915 Graphics Driver
  Docs](https://www.google.com/search?q=https://www.kernel.org/doc/html/latest/gpu/i915.html)).
* `i915.enable_fbc=1`: Enables Frame Buffer Compression to save memory bandwidth and reduce power draw ([Intel Graphics
  Documentation](https://www.google.com/search?q=https://01.org/linuxgraphics)).
* `intel_pstate=active`: Sets the active CPU performance scaling driver ([Linux Kernel CPU Performance Scaling Docs](https://www.google.com/search?q=https://www.kernel.org/doc/html/latest/admin-guide/pm/intel-pstate.html)).
* `nvme_core.default_ps_max_latency_us=0`: Disables deep NVMe power-saving states to eliminate storage I/O latency and
  PCI bus disconnects ([Linux Kernel NVMe Driver
  Parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)).

* **GPU Module:** Loads the `i915` kernel module on boot ([Arch Wiki: Kernel Modules](https://wiki.archlinux.org/title/Kernel_module)).
* **Disabled Undervolting:** Deploys `templates/intel-undervolt.conf.j2` with `enable false` and ensures
  `intel-undervolt.service` is stopped to prevent systemd service failures caused by HP BIOS microcode locks ([Intel
  Plundervolt Vulnerability /
  INTEL-SA-00289](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00289.html)).

---

## Troubleshooting: PAM Lockouts

CachyOS enforces strict authentication limits via `pam_faillock`. Rapid connection attempts or password mismatches will
temporarily lock accounts out of `sudo` privilege escalation, even while SSH key logins continue to work.

1. **Diagnosing Lockouts**

```bash
sudo faillock
sudo faillock --user kruse

```

1. **Clearing Lockouts**

```bash
sudo faillock --reset
sudo faillock --user kruse --reset

```

## Secret scanning

Run `./githooks-setup.sh` once per checkout. The `pre-commit` hook in `.githooks/` runs `gitleaks` on the staged
changes, `yamllint`, `ansible-lint` and `markdownlint-cli2`, and the `pre-push` hook runs `trufflehog` on the commits
being pushed. All of them must be installed; the hooks refuse to run without them. Scan the whole history with
`gitleaks git --redact` and `trufflehog git file://$PWD`. Never bypass the hooks with `--no-verify`. The workflow
`.github/workflows/checks.yml` repeats all of it on GitHub, on every push ([ADR
0020](./adr/0020-linters-in-the-hook-and-a-checks-workflow.md)).

## Project page and licence

`index.html` is the project page, published with GitHub Pages by `.github/workflows/static.yml` (only the page files
`index.html`, `style.css`, `menu.js`, `hero-bg.svg` and `favicon.svg` are deployed, not the playbooks). The layout (bar
with
menu, wave banner with a `hanskruse.eu` button, footer), the shared files, the workflow and the licence are the same in
all the playbook repositories (kos, mikmakmuk, multiberry, samos). Released under the [MIT License](./LICENSE), (c) 2026
Hans Kruse.
