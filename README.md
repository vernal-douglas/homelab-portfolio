# Home lab: secure DevSecOps platform

A single-host home lab where virtual machines are built by Terraform through a GitHub Actions pipeline, running a vanilla Kubernetes cluster. The goal is to design, secure and document a cloud-native platform the way an architect would: every choice recorded with its reasoning, every security control mapped to NIST 800-53 Rev 5.

This repo holds the write-ups, diagrams and sanitized code. The working Terraform lives in a separate private repo, because a self-hosted runner on a public repo would let anyone run code on the lab.

## What's built

- **Hypervisor:** Proxmox VE on a small-form-factor PC (32 GB RAM). Admin access by SSH keys only, TOTP 2FA on the web UI, remote access through Tailscale with no open router ports
- **VM templates:** Debian 13 cloud images with cloud-init and the QEMU guest agent; every VM is a full clone
- **Infrastructure as code:** Terraform (bpg/proxmox provider) builds the VMs. A pull request runs `terraform plan`; merging to `main` runs `terraform apply` on a self-hosted GitHub Actions runner
- **Least-privilege automation:** the pipeline's Proxmox API token can only touch VMs in its own resource pool. A separate, broader token stays on the jump box, which builds the runner itself, so the pipeline can never manage or destroy its own runner
- **Kubernetes:** one control plane and two workers, built with kubeadm (v1.37), containerd 2.x, and Calico for networking and NetworkPolicy. Managed with kubectl and k9s from the jump box. Tested with a deployed web app, self-healing, and scaling

## Architecture

```mermaid
flowchart LR
  subgraph host["Proxmox host"]
    mgmt["Jump box<br/>Terraform, Git, kubectl"]
    runner["Self-hosted runner<br/>pipeline Terraform"]
    subgraph k8s["Kubernetes cluster"]
      cp["Control plane"]
      w1["Worker 1"]
      w2["Worker 2"]
    end
  end
  dev["Workstations"] -->|"SSH (LAN or Tailscale)"| mgmt
  mgmt -->|"push, pull requests"| gh[("GitHub<br/>private repo")]
  runner -->|"polls for jobs, outbound only"| gh
  mgmt -->|"builds runner<br/>(bootstrap token)"| runner
  runner -->|"builds node VMs<br/>(pool-scoped token)"| k8s
  mgmt -->|"kubectl"| cp
```

## Plan and progress

| Phase | Focus | Status |
| --- | --- | --- |
| Foundation | Proxmox, hardening, templates, Terraform pipeline, token split, kubeadm cluster | Done |
| AWS starter track | Account baseline in Terraform (least-privilege IAM, MFA), CloudTrail, budget alarm | Planned |
| 1. Document it like an architect | Architecture, design decision log, threat model, demo app choice | In progress |
| 2. Harden the cluster | CIS benchmark (kube-bench) before and after, RBAC, network policies, Pod Security Standards, secrets, jump box hardening | Planned |
| 3. Secure the pipeline | Image and IaC scanning, admission policies, image signing, SBOMs, GitOps with Argo CD | Planned |
| 4. Lightweight visibility | API audit logging, runtime alerts, central logs and dashboards, alerts mapped to MITRE ATT&CK | Planned |
| 5. Rebuild it in AWS | The same patterns in AWS with Terraform | Planned |

Each phase ends with a write-up: what I built, why, the controls it covers, and what I learned.

## Repository layout

| Folder | Contents |
| --- | --- |
| `docs/` | Architecture, design decision log, threat model |
| `writeups/` | One write-up per phase |
| `code/` | Sanitized copies of the real Terraform, workflow and manifests |

## Publishing rules

- Code moves one way only: from the private repo to this one, copied by hand and sanitized
- No tokens, tfvars, state files, kubeconfigs, private IP addresses or network names
- Secret scanning and push protection are on
